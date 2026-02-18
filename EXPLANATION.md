- The bug was about tokens of plain Object nature (a token can be null, instance of OAuth2Token or a plain Object) they are not handled so the token will never be refreshed and the 3rd test will fail.

- In the request method of httpClient class I have replaced !(this.oauth2Token) condition by !(this.oauth2Token instanceof OAuth2Token) so we can handle at the same time the case of a null token and a plain Object token due to the instanceof operator functioning.  

- One real case tests doesn't handle is when the plain Object is an instances of a subclass of OAuth2Token with an unexpired token. An edge case may be a plain object with same structure as OAuth2Token and unexpired token yet the answer isn't the accessToken we are looking for.  