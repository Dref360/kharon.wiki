We use the Oauth2 protocol to authenticate users. 

More precisely, the frontend gets a code from Google, sends it to the backend which can then use the code to authentify the user.
We can then return the token to the frontend which can use it to authentify future requests.

* [OAuth wih a authorization code request](https://www.oauth.com/oauth2-servers/access-tokens/authorization-code-request/)
* [Library to use Google Auth in Reac](https://github.com/MomenSherif/react-oauth)
* [Good explanation on how to get an access token from Google from an access code](https://stackoverflow.com/questions/8311836/how-to-identify-a-google-oauth2-user)
* [Useful JSON Web Token converter](https://jwt.io/)
* [Implement Google Auth with FastAPI](https://prokofyev.ch/implementing-google-login-with-javascript-and-fastapi/)
* [FastAPI Bearer dependency](https://fastapi.tiangolo.com/reference/security/#fastapi.security.OAuth2AuthorizationCodeBearer)