1. Go to your SUPLA Cloud, log in and go to Account -> Integrations -> My OAuth Apps.
2. Create new OAuth application:
  * Name: SUPLA Scripts
  * Callback URLs: `https://your.supla.scripts.address.com/authorize`
3. Go to the server where you have installed SUPLA Scripts and provide the following configuration in `var/config/config.json`:

    ```
    "oauth": {
      "cloudUrl": "https://your.supla.cloud.address.com",
      "scriptsUrl": "https://your.supla.scripts.address.com",
      "clientId": "PUBLIC_ID_OF_CREATED_OAUTH_APP",
      "secret": "SECRET_OF_CREATED_OAUTH_APP"
    }
    ```
4. Restart SUPLA Scripts.