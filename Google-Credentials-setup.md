To set up the Google Credentials - you need to follow these steps:

1. Set up a Google Account
2. Go to https://developers.google.com/workspace/guides/create-project and follow these steps
3. Once completed, go to the `APIs and services` and open the `Credentials` section
4. Select to **Create Credentials** -> OAuth client ID -> Application Type: `Desktop` -> Name: Whatever you see fit for the backend repo. Repeat the steps for the frontend, but use the Application Type: `Web Application`.
5. Once created, get the client id and client secret for the credentials (can be found by opening the item in `OAuth 2.0 Client IDs`.) These will be used for both the repositories.
6. Be sure to confirm if the GMail API is enabled on your project, via the Google Cloud Console.

Follow the Getting Started on the ReadMe.md of Juno Backend to continue with that setup. Or follow the Getting Started on Juno Core.
