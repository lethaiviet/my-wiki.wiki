To use nodemailer, you need to understand more deeply about it [https://nodemailer.com/about/](https://nodemailer.com/about/).

You CANNOT use the normal way below to access Gmail and send email
```javascript
nodemailer.createTransport({
  pool: true,
  host: "smtp.example.com",
  port: 465,
  secure: true, // use TLS
  auth: {
    user: "username",
    pass: "password",
  },
});
```
Because you need setup your account Gmail with "**Less secure apps**" but the feature is no longer supported by google
![image](https://user-images.githubusercontent.com/59600580/175294204-bd56e74e-9f36-40bd-a618-c3c385fecd90.png)

Hence, we should use nodemailer with auth02.

### Create OAuth 2.0 Client IDs for your account Gmail
Setup Account Gmail following all steps in [Installation > Create client_secret.json for your account gmail](https://github.com/lethaiviet/GmailAPI#installation)
 
On "9.Fill out the form as the image" steps. We have some little differents 
1. Select: Create creadentials > oauth client ID
2. Select "Web application" type
3. Set `https://developers.google.com/oauthplayground` to **Authorized redirect URIs**

![image](https://user-images.githubusercontent.com/59600580/175295571-7b02e7a5-2ee3-4ffe-8630-faa1433b50c3.png)

After the preceding steps, you have clientId and clientSecret from the new OAuth 2.0 Client IDs that have just been created.
But to create the transport from nodemailer you need `refreshToken` and `accessToken`. The sample code:
```nodejs

let transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: {
        type: "OAuth2",
        user: "your-acount@gmail.com",
        clientId: YOUR_CLIENT_ID,
        clientSecret: YOUR_CLIENT_SECRET,
        refreshToken: YOUR_REFRESH_TOKEN,
        accessToken: "YOUR_ACCESS_TOKEN",
        expires: 3000,
    },
});
```

### Get `refreshToken` and `accessToken` from API
1. Go to https://developers.google.com/oauthplayground/
2. Click the gear icon to input your client id and secret

![image](https://user-images.githubusercontent.com/59600580/175298869-2be43250-e412-4ca4-820a-beb031511463.png)

3. Input `https://mail.google.com` to textbox > click `Authorize API` button

![image](https://user-images.githubusercontent.com/59600580/175299357-07e8e221-0593-4c31-871e-e9a982d06a66.png)

4. Click Step 2 on the sidebar > click "Exchange authorization code for tokens"

![image](https://user-images.githubusercontent.com/59600580/175299788-db56b65d-dc42-486c-be4e-5ded0a7df4e1.png)

OK now we have enough the balls to invoke the dragon for your wish :)

### Run this snipe code to check if it work correctly or not

``` javascript
const os = require('os');
os.hostname = () => 'localhost'; //workaroud to fix the error :)

const nodemailer = require('nodemailer');

let transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: {
        type: "OAuth2",
        user: "your-acount@gmail.com",
        clientId: YOUR_CLIENT_ID,
        clientSecret: YOUR_CLIENT_SECRET,
        refreshToken: YOUR_REFRESH_TOKEN,
        accessToken: "YOUR_ACCESS_TOKEN",
        expires: 1,
    },
});


transporter.sendMail({
    from: "your-acount@gmail.com",
    to: "your-acount@gmail.com",
    subject: "Message",
    text: "I hope this message gets through!",
});

console.log("DONE");
```

NOTE: if you use **avast free anti-virus**, you need to disable it before running script. Happy codding!