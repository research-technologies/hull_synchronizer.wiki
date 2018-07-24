## JWT application setup
https://developer.box.com/docs/setting-up-a-jwt-app

1. Login as __archivematica user__ using the [university of hull box account](https://universityofhull.app.box.com)
2. Click on __Dev Console__ in the left hand menu and go to the Box developer console ([link](https://universityofhull.app.box.com/developers/services))
3. click on the __Create New App__ option.
4. On the next page, click on the type of application you'd like to build (__Custom App__) and click the Next button.
5. On the authentication method page that comes up, click on the option for __OAuth 2.0 with JWT__ and click the Next button.
6. Give your application a unique name (__AutoArchiver__), click the Create App button, then click the View Your App button on the next page.
7. Your newly created JWT application ([app link](https://universityofhull.app.box.com/developers/console/app/616045/)) will be presented on the Configuration page, allowing you to further configure it. To do so, adjust these settings:
    * Access: 
        * Application Access
    * Scopes:
        * Read all files and folders stored in Box
        * Read and write all files and folders stored in Box
        * Manage users
        * Manage groups
        * Manage webhooks
    * Advanced Features
        *  Perform actions as users will allow your application to make API requests on behalf of a user, instead of the app itself.
        *  Generate user access tokens will allow you to access APIs without the user having to log in with their credentials. 
    * Generate a Public / Private Keypair
        * Click on the button __generate a public or private key pair__
        * Save the box config.json file (611889_t7g8sady_config.json)
    * Request the system administrators to grant access to the app (this step needs to be done everytime the scope of the app is modified)

To test the app using the developer token (valid for 60 mins)
```
curl https://api.box.com/2.0/folders/0 -H "Authorization: Bearer 3kkB4NijFP3Wkzl5SK1ZuwNk2gnWz2v0"
```

## Authenticate with JWT
https://developer.box.com/docs/authenticate-with-jwt

## Work with Webhooks
https://developer.box.com/docs/work-with-webhooks