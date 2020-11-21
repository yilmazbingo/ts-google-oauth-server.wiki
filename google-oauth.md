Welcome to the ts-google-oauth-server wiki!

Once user clicks on Login, it will be redirected to "/auth/google" and from here express server (passport.js handles this) forwards this request to Google to let user gives our application permission to read its google information. We also send our appId along the request to Google to identify our app. Google will show the permission page to the user and once user grants permission to our app, google will redirect the user to "auth/google/callback". I already added this url when I register my app to google. Google will also add a query parameter "code=randomNumber" to the url.

`auth/google/callback?code=12345`

This app will use the code to make a follow up request to read the user's information. This code will will tell Google that, I am just granted permission and here is the proof. 