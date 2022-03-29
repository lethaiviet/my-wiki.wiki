1. Create a new repo on GitHub.
2. Add and commit the source code on the above repo.
3. Install the `gh-pages`libbrary by running the following command-line.

> ```bat
> npm install --save gh-pages
> ```

4. Add the `homepage` property into the **package.json** file such as below.

> ```json
> "homepage": "http://{your-github-name}.github.io/{your-repo-name}",
> ```

5. Modify `script` property in the **package.json** file such as below.

> ```json
>   "scripts": {
>     "predeploy": "npm run build",
>     "deploy": "gh-pages -d build",
>     "start": "react-scripts start",
>     "build": "react-scripts build && copy /y build\\index.html build\\404.html",
>     "test": "react-scripts test",
>     "eject": "react-scripts eject"
>   },
> ```

6. Run `npm run deploy` to deploy react to the GitHub page.