To can use nodemailer, you need to understand more profound about it [https://nodemailer.com/about/](https://nodemailer.com/about/).

You CANNOT use the way below to access Gmail and send email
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