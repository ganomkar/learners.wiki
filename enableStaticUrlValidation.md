To make your Spring Boot application work with Postman when `enableStaticUrlValidation` is set to `true`, you need to ensure that Postman’s `redirect_uri` is allowed by your OAuth2 configuration. Here's how you can do this:

### Steps to Make Postman Work:

1. **Identify Postman’s Redirect URI:**
   - Postman typically uses `https://oauth.pstmn.io/v1/callback` as the `redirect_uri` for handling OAuth2 flows.
   - You need to ensure that this URI is recognized and allowed by your Spring Boot application.

2. **Add Postman’s Redirect URI to Your OAuth2 Configuration:**

   In your `application.yaml`, add the Postman `redirect_uri` to the list of allowed redirect URIs for your OAuth2 client. Here’s how you can configure it:

   ```yaml
   security:
     oauth2:
       client:
         registration:
           my-client:
             client-id: my-client-id
             client-secret: my-client-secret
             redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
             additional-redirect-uris: 
               - "https://oauth.pstmn.io/v1/callback"  # Allow Postman redirect URI
         provider:
           my-provider:
             authorization-uri: https://provider.com/oauth2/authorize
             token-uri: https://provider.com/oauth2/token
             user-info-uri: https://provider.com/oauth2/userinfo
       enableStaticUrlValidation: true  # Keep validation enabled
   ```

   **Explanation:**
   - **`redirect-uri:`** This is the URI template used by your UI, typically something like `https://your-app.com/login/oauth2/code/my-client`.
   - **`additional-redirect-uris:`** Add Postman’s `redirect_uri` here to allow it alongside the UI’s redirect URI.

3. **Configure Postman for OAuth2:**

   - In Postman, set up the OAuth2.0 authorization.
   - Use `https://oauth.pstmn.io/v1/callback` as the redirect URI in Postman’s OAuth2 settings.

4. **Test the Integration:**

   - After making these changes, use Postman to initiate an OAuth2 flow. Postman will redirect to its own callback URI (`https://oauth.pstmn.io/v1/callback`), and your Spring Boot application should accept this as a valid redirect URI.

### Summary of Changes:

1. **Add Postman’s redirect URI** (`https://oauth.pstmn.io/v1/callback`) to your OAuth2 client configuration under `additional-redirect-uris` in `application.yaml`.
2. **Ensure Postman is configured** to use this `redirect_uri` during OAuth2 authorization.
3. **Test the setup** to confirm that Postman can now successfully complete the OAuth2 flow with your application.

These changes should allow Postman to work correctly with your OAuth2-secured Spring Boot application while keeping `enableStaticUrlValidation` set to `true`.