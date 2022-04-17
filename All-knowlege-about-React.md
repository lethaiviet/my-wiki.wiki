## How to create a first app with react

To create a first app with react, it's really easy if you installed [Nodejs and npm](https://nodejs.org/en/).
Before creating an app, You need to install with the below commands
```bat
npm install -g fs-extra
npm install -g create-app-react
```

And create app with:
```bat
create-app-react your-app-name
```

## How to kill client-server-React
Sometimes, we turn off incorrectly the client-server. Then we cannot redeploy with the default port. We need to kill the existing port by [kill-port](https://www.npmjs.com/package/kill-port)
```
npm install --global kill-port
kill-port 3000
```

