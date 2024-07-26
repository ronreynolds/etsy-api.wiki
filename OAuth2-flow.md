the purpose of this wiki is to document the specific calls/sequences required to get and renew an OAuth2 access/refresh token-pair.  note, there is/was an OAuth(1) but this doc is only talking about OAuth2 and in the interest of laziness if i say "OAuth" from this point onward i mean "OAuth2".

some parts of this sequence are Etsy-specific but since i've only done OAuth with Etsy i'm not certain how specific they are.
i do know that OAuth2 contains more "fill in the blanks" customizations than many folks would have preferred which makes it both adaptable (to a business's needs) and vague (from an implementation POV). 

## Prerequisite (one time)
a prerequisite to getting OAuth working with Etsy is to register your application with your Etsy developer account
1. https://www.etsy.com/developers/your-apps - must have or create a developer account with Etsy
1. create an application registration within your dev account
1. wait forever for Etsy staff to approve it (seriously, like months)
   1. during this wait period it'll be in "Pending Approval" status and there is no way to make it go faster (unless maybe you know someone at Etsy?)
1. upon approval you'll receive a API key which contains a keystring and a shared secret
   1. the keystring is also referred to as the client-ID; it's not terribly secret but it is super important for even non-OAuth API use
   1. no idea what the shared secret is for yet
1. for OAuth you'll also have to register a callback URL for your app
   1. this is a critical piece of security as it prevents others from receiving your OAuth code response
   1. many callback URLs can be registered but they must be world-visible since Etsy will be invoking them from their servers to receive the OAuth code which is required to get the OAuth access/refresh tokens

## Get OAuth Code (one time per user/permission pair)
this sequence establishes trust between your application ("client"), a Etsy user ("resource owner"), and Etsy ("resource server", "authentication server") to access the user's Etsy store ("protected resource").  (all names in parenthesis are proper OAuth verbiage). 

1. generate a URL (most likely to place into a simple HTML anchor to be served up to the user) that the user will click in a browser to send them to Etsy to grant your application specific permissions to their store; the URL is of the following form (from my oauth-index.php): 
   * ```php 
     $etsyUrl = "https://www.etsy.com/oauth/connect?response_type=code&code_challenge_method=S256".
                "&redirect_uri=".rawurlencode($callbackUrl).
                "&client_id=".rawurlencode($clientId).
                "&scope=".rawurlencode($scopeList).
                "&state=".rawurlencode($requestId).
                "&code_challenge=".rawurlencode($pkcePair["code_challenge"]);
     ```
   * `response_type=code` tells Etsy what form of callback response you'd like; this is the only option AFAIK.
   * `code_challenge_method=S256` tells Etsy that the algorithm used to generate the code_challenge was `SHA-256`; this is the only option AFAIK.
   * `redirect_uri` is one of the values you registered as approved callback URLs for your application
   * `client_id` is the application keystring you received when your app registration was finally approved by Etsy
   * `scope` is a URL-encoded space-delimited list of permissions you want granted to your application; 
     * e.g., `$scopeList = "address_r billing_r cart_r email_r favorites_r feedback_r listings_r profile_r recommend_r shops_r transactions_r";`
   * `state` is a random one-time request-ID used to validate the callback from Etsy containing the code to prevent others from impersonating Etsy and sending your callback URL a fake OAuth-code
     * e.g., `$requestId = RandomString::getUrlSafe(32); // nonce; one per request`
   * `code_challenge` is a base64-url-encoded SHA-256 of a random blob (the PKCE "verifier")
     * from https://datatracker.ietf.org/doc/html/rfc7636#appendix-A: 
     * `function base64urlencode(string $bytes): string { return rtrim(strtr(base64_encode($bytes), '+/', '-_'), '='); }`
1. the requestId and PKCE.verifier should be saved somewhere (i use a SQL DB) for verifying in the callback
1. the user follows the above URL to Etsy where they are prompted with an accept/deny option (assuming the browser's user is currently authenticated with Etsy)
1. the user accepts (or denies; in which case this is where the OAuth path ends) and Etsy invokes the `redirect_uri` via HTTP-GET with URL params `state` and `code`.
   * `state` is the (random and unguessable) request-ID sent to Etsy in the original URL
   * `code` is the OAuth access-code needed to request the access/refresh token pair next
   * if things go sideways Etsy might also send `error`, `error_description`, and `error_uri` params instead; in which case i think logging them to your server log is the best you can do. 
1. the callback URI handler should now save the oauth-code with the request-ID (in my case i update the SQL record generated with the original request)

## Get OAuth Access and Refresh Tokens (every time you lack or have an expired (1h) oauth-access-token)
at this point we have all the bits we need to request our first access/refresh token pair.  i do believe the oauth-code received in the callback is short-lived so you probably won't want to wait very long to use it.

from your application you'll want to provide the following fields (note, not all are required all the time):
* `CLIENT_ID` = the API's keystring from the original registry (which is now used to look up the OAuth permissions and other values)
  * needed all the time; you could probably hard-code this one as it's unlikely to ever change
* `OAUTH_CALLBACK` = the URL used to call `oauth-callback.php`
  * only needed for first-time access/refresh token request
* `OAUTH_CODE` = the `code` we received via the OAuth callback URL
  * only needed for first-time access/refresh token request
* `OAUTH_VERIFY` = the PKCE `verifier` we generated in the OAuth index.php and stored in the DB
  * only needed for first-time access/refresh token request
* `OAUTH_TOKEN` = the access-token we may not have received yet
  * needed for all authenticated API calls; likely to have expired (only good for 1 hour)
* `OAUTH_REFRESH` = the refresh-token we may not have received yet either
  * needed to request new access-token (good for 90 days and each new access/refresh token pair provides a new one)

which leads to this logical flow:
1. `if OAUTH_TOKEN == null`
   1. `if OAUTH_CODE == null`
      1. in my original code (before the PHP introduction) this is where i generated the URL i would then copy into my browser
      1. i've since switched to PHP because i need something world-visible to receive the callback data (and i wasn't about to make my in-home Linux server visible to the world if i could help it)
      1. i would then copy this URL into an Etsy-authenticated browser session to trigger the accept/deny response from Etsy and receive the code that way.
   1. `else // we have the OAUTH_CODE; time to use it to get access-tokens`
      1. HTTP-POST to https://api.etsy.com/v3/public/oauth/token 
         * header: `Content-Type : application/x-www-form-urlencoded`
         * body: `grant_type=authorization_code&client_id=<CLIENT_ID>&redirect_uri=<OAUTH_CALLBACK>&code=<OAUTH_CODE>&code_verifier=<OAUTH_VERIFY>`
           * all values are URL-encoded
      1. the response is a JSON map of the form `{"access_token":<OAUTH_ACCESS_TOKEN>, "refresh_token":<OAUTH_REFRESH_TOKEN>, "token_type":"Bearer", "expires_in":3600, "error":null, "error_description":null}`
         * 3600 is the number of seconds in an hour (after which time you'll have to request a new access-token with the refresh-token)
         * if `error` and `error_description` aren't null then... good luck. :-/
      1. at this point we have a access/refresh token pair we can now use to call the Etsy API for 1 hour

### Validate OAuth access token before use
before using an OAuth access-token (new or expired) i like to verify it works before executing the actual application (makes error handling simpler) and so i use `new OtherApi(Configuration.getDefaultApiClient()).tokenScopes(oauthToken)`, which will throw an `ApiException` if the OAuth token isn't valid
* this endpoint should be quite fast as it only returns the permissions granted to a token after validating that it's usable
* if it throws an exception (`401 - {"error":"invalid_token","error_description":"access token is expired"}`) we go into the refresh code below.

### Using Refresh token to get new access/refresh token pair
to refresh the OAuth token pair we use a request similar to the one that issued the original pair:
1. HTTP-POST to https://api.etsy.com/v3/public/oauth/token
   * `Content-Type:application/x-www-form-urlencoded`
   * `grant_type=refresh_token&client_id=<CLIENT_ID>&refresh_token=<OAUTH_REFRESH>`
1. the body returned is identical to the original token-pair request
   * in fact since we don't need the `code_verifier` nor `redirect_uri` you could say the refresh token is more powerful and less secure (as it requires less supporting secrets to use) than the original OAuth code.

# Closing thoughts
i do recognize there's an edge-case i explicitly did not handle - what happens if the token expires while you're using it.  i don't really have this edge-case risk in my batch-style environment unless the job takes more than an hour to run, in which case i have bigger problems.  or if the job reruns in less than an hour (in which case the lifespan of the access-token it reuses is less than 3600 seconds).  it's a trade-off between robustness/resiliency (refresh the token as-needed between request) and simplicity (verify the token once on startup and just run with it).  also so far my app is only read-only; when it starts making writes i will address this issue; and it should be quite simple - detect the current access-token has expired and then use the refresh token to get a new one; in fact one could easily argue that it's simpler to just get a fresh access/refresh pair on startup and ignore the previous access-token (and the need to test it).  actually i'll probably refactor the code to do just that.  thanks rubber-duck wiki. :)