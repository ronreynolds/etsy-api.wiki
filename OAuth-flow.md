the purpose of this wiki is to document the OAuth-specific calls/sequences required to get and renew an OAuth token.
some parts of this sequence are Etsy-specific but since i've only done OAuth with Etsy i'm not certain how specific they are.
i do know that OAuth2 contains more "fill in the blanks" customizations than many folks would prefer. 

## Prerequisite
a prerequisite to getting OAuth working with Etsy is to register your application with Etsy
1. https://www.etsy.com/developers/your-apps - must have or create a developer account with Etsy
1. create an application registration within your dev account
1. wait forever for Etsy staff to approve it (seriously, like months)
  1. during this wait period it'll be in "Pending Approval" status and there is no way to make it go faster (unless maybe you know someone at Etsy?)
1. upon approval you'll receive a API key which contains a keystring and a shared secret (no idea what the shared secret is for yet)
  1. the keystring is also referred to as the client-ID; it's not terribly secret but it is super important for even non-OAuth API use
1. for OAuth you'll also have to register a callback URL for your app; this is a critical piece of security
  1. many callback URLs can be registered but they must be world-visible since Etsy will be invoking them from their servers to receive the OAuth code which is required to get the OAuth access/refresh tokens

## Get OAuth Code
this sequence establishes trust between your application ("client"), a Etsy user ("resource owner"), and Etsy ("resource server", "authentication server") to access the user's Etsy store ("protected resource").  (all names in parenthesis are proper OAuth verbiage). 
1. generate a URL (most likely to place into a simple HTML anchor to be served up to the user) that they will click in a browser to send them to Etsy to grant your application specific permissions to their store; the URL is composed of the following parts:
  1. `https://www.etsy.com/oauth/connect?response_type=code&code_challenge_method=S256&client_id=<your app's keystring>&redirect_uri=<URL-encoded callback URL registered for your app>&scope=<URL-encoded space-delimited list of permissions your app wants>&state=<a unique request-ID>&code_challenge=<PKCE challenge-code>`
    1. 

## Get OAuth Access and Refresh Tokens
