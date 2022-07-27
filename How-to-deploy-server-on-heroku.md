### 1. Create an app on the Heroku dashboard
- Login and goto [https://dashboard.heroku.com/apps](https://dashboard.heroku.com/apps)
- Click the **"New"** button > **"Create new app"**.

> ![image](https://user-images.githubusercontent.com/59600580/160322504-cdf17e15-e986-4d0f-b1b9-ec8b1482e5a9.png)

- Fill in an available name to the "App name" textbox > "Create app".

> ![image](https://user-images.githubusercontent.com/59600580/160322683-55098fe7-fb98-4129-9803-3413b37d12fa.png)

### 2. Add a branch to Heroku server via git command
- Copy source code to empty folder.
- Run `git init` to initialized empty Git repository.
- Run `heroku git:remote -a "your-app-name-heroku"` to link your branch to heroku server.
- Run `git add .` and `git commit -am "initial commit"` to commit source (or use TortoiseGit GUI).
- Run `git push heroku master` to deploy your branch to heroku server.
- If there's any error, run `heroku logs -t -a "your-app-name-heroku"` to tail the logs live.
- Run `heroku restart -a "your-app-name-heroku"` to restart app without pushing a new version.
- Open bash with `heroku run bash --app myaplication`

NOTE: Check the scripts section of the "package.json" file in your source code. It should be similar to the example below:
```
{
  "name": "game-server",
  "version": "1.0.0",
  "description": "",
  "main": "app.js",
  "scripts": {
    "build": "rimraf dist && tsc",
    "postinstall": "npm run build",
    "start": "node dist/app.js",
    "test": "echo \"Error: no test specified\" && exit 1",
    "start:dev": "nodemon",
    "lint": "eslint . --ext .ts",
    "dev-watch": "tsc-watch --onSuccess \"node dist/app.js\""
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "app-root-path": "^3.0.0",
    "cors": "^2.8.5",
    "dotenv": "^8.2.0",
    "express": "^4.17.1",
    "lodash": "^4.17.20",
    "rxjs": "^6.6.3",
    "socket.io": "^3.0.4",
    "socket.io-client": "^3.1.0",
    "winston": "^3.3.3"
  },
  "devDependencies": {
    "@types/app-root-path": "^1.2.4",
    "@types/express": "^4.17.11",
    "@types/lodash": "^4.14.168",
    "@types/node": "^14.14.22",
    "@types/socket.io": "^2.1.12",
    "@types/socket.io-client": "^1.4.35",
    "@typescript-eslint/eslint-plugin": "^4.14.0",
    "@typescript-eslint/parser": "^4.14.0",
    "eslint": "^7.18.0",
    "nodemon": "^2.0.7",
    "rimraf": "^3.0.2",
    "ts-node": "^9.1.1",
    "typescript": "^4.1.3"
  }
}
```
