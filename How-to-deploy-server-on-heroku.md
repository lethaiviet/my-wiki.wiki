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
- If there's any error, run `heroku log -t -a "your-app-name-heroku"` to tail the logs live.
- Run `heroku restart -a "your-app-name-heroku"` to restart app without pushing a new version.
