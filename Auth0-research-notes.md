Auth0 is free of the first 7,000 users and is also standard in the industry, therefore I decided to go with their solution.
I followed these 2 tutorials:
* https://auth0.com/blog/beginner-vuejs-tutorial-with-user-login/
* https://auth0.com/blog/how-to-make-secure-http-requests-with-vue-and-express/

# Basic Authentication set-up

**Before doing anything else: set up a database where to hold the user information. I think MySQL should do the trick. Can't remember all the steps to set it up, but I might write another writeup to have that done.**

These are the steps to set up an Auth0 application:

1. Create a new application in the Auth0 management dashboard. DONE
2. Create a new authorization API in the Auth0 management dashboard. DONE
3. Install the `auth0-spa-js` package
4. Create an authentication module as shown in https://auth0.com/blog/beginner-vuejs-tutorial-with-user-login/
5. Create an `auth.config.file` that will contain the following information:

{
  "domain": "your-domain.auth0.com",
  "clientId": "your-client-id",
  "audience": "https://your-identifier.com"
}

Refer to the **README.md** of https://github.com/auth0-blog/vue-express-auth, the **Finding your `auth_config` values** section to find out what information to put in which fields of the `auth.config.file`.

6. Add the **Auth0Plugin** created in step 4 to `main.js`
7. Create an `isAuthenticated` property in the vuex store.
8. Create Login page and wire the button to the api (follow the tutorial on the same page mentioned above).

# Secure the api with Node.js and Express.js

This part relies mainly on the steps and instructions listed in https://auth0.com/blog/how-to-make-secure-http-requests-with-vue-and-express/ 

In the particular case of my website, the api will be used to retrieve the user information when they log in to the website (view this information and modify it for future orders). I will need to create a separate file, named `user-details.js` where to set up the CRUD operations.

We need a Node.js/ Express api that will be hosted separately from the Vue.js client. It will rely on JWT to secure the http requests. Yje tutorial is quite clear on how to do it.

In the case of this website, we want the middleware function `checkJwt` to block access to the get user details url.

The last step is to send access tokens from the client. 





