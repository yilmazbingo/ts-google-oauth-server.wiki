Welcome to the ts-google-oauth-server wiki!

## Here is step by step how google oauth works:

- Once user clicks on Login, it will be redirected to "/auth/google" and from here express server (passport.js handles this) forwards this request to Google to let user gives our application permission to read its google information. We also send our appId along the request to Google to identify our app. 
 ```
  app.get(
    "/auth/google",
    passport.authenticate("google", { scope: ["profile", "email"] })
  );
```
  With passing "google", passport.js knows that it will use GoogleStrategy

- Google will show the permission page to the user and once user grants permission to our app, google will redirect the user to "auth/google/callback". I already added this url when I register my app to google. Google will also add a query parameter "code=randomNumber" to the url. Our app will use this code to make a follow up request to read the user's information. This code will tell Google that, I am just granted permission and here is the proof. This is the typical response from google
```
https://accounts.google.com/o/oauth2/v2/auth?response_type=code&
redirect_uri=http%3A%2F%2Flocalhost%3A5000%2Fauth%2Fgoogle%2Fcallback&
scope=profile%20
email&client_id=11363729904-beksf6jgbhomrqeip25mva8v71og1rmf.apps.googleusercontent.com

```
redirect_uri is where user is redirected after it gave us permission. We give this information to google when we register our app so that a malicious user, cannot redirect the user to a different server by providing a trusted company's client_id which is public.

