# Access tokens and refresh tokens

[Read my article on Medium](https://medium.com/@sunilnaginbhai/access-tokens-and-refresh-tokens-what-i-learned-about-authentication-6dc64fba584f)

An access token accompanies a request to a protected route. A refresh token lets the client request a new access token when the current one expires.

## Example session

1. The user signs in and starts a session.
2. The client sends an access token with a request for the user’s profile.
3. When the token expires, the client requests a refresh. If the refresh succeeds, it retries the request. If the session has ended, it prompts the user to sign in again.

See the [Zevyq authentication tests](https://github.com/sunilnaginbhai/Zevyq/blob/main/backend/test/auth.test.js) for examples of cookie handling and session checks.
