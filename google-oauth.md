Welcome to the ts-google-oauth-server wiki!

## Here is step by step how google oauth works:

- Once user clicks on Login, it will be redirected to "/auth/google" and from here express server (passport.js handles this) forwards this request to Google saying that "this user gives our application permission to read its google information". We also send our appId along the request to Google to identify our app. 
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

- After Google sees that our follow up request is legit, it will redirect the result to "auth/google/callback". at this point, passport will call its callback function:
```
passport.use(
  new GoogleStrategy.Strategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      callbackURL: "auth/google/callback",
    },
    // this is called when user is redirected back to our app
    async (accessToken, refreshToken, profile, done) => {
      const existingUser = await User.findOne({ googleId: profile.id });
      if (existingUser) {
        done(undefined, existingUser);
      }
      const user = await new User({ googleId: profile.id }).save();
      done(undefined, user);
    }
  )
);

```
inside this callback, passport.js handles saving user to database. 

- Then, done() will be called. this will make the flow pass to `passport.authenticate("google")`

    ` app.get("/auth/google/callback", passport.authenticate("google")) `
 
 passport.js will call `req.login()` this is where our session gets generated. req.login() will initiate the `serializeUser()` which determineds which data of the user should be stored in the session. in this app, I am using user.id. and since i m storing only user.id, I use `cookie-session` package.

```
passport.serializeUser(
  (user: UserDoc, done: (err: any, user: UserDoc) => void) => {
    done(null, user.id);
  }
);
```
this function will assign the serialized object to `req.session.passport.user`. By now, session is created and cookie is sent to the user

- when user makes subsequent request to our server, that cookie automatically will be added to the request. To have express enable the cookies and be aware of cookies, we use "cookie-session". since we store only user.id inside the cookie, we dont need to use the express-session to store the data into database. I believe we can store up to 4 kb data into cookie, express-session stores the cookie data in the database and just keeps the database id of this cookie data.  cookie-session will decrypt the data inside the cookie and assign it to `req.session`.
  `req.session={passport:{user:"userId"}`

-  Passport.js will call 
`app.use(passport.initialize());`
this function checks if `req.session.passport.user` exists, if it does it will call `passport.session()`. if it finds a serialized user object in the session, it will consider this req is authenticated. And then `deserializeUser()` will be invoked. it will retrieve the user and attach it to `req.user`
```
passport.deserializeUser(
  async (id: string, done: (err: any, user: UserDoc) => void) => {
    const user = await User.findById(id);
    if (user) {
      done(null, user);
    }
  }
);
```
