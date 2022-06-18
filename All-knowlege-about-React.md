## How to create a first app with react

To create a first app with react, it's really easy if you installed [Nodejs and npm](https://nodejs.org/en/).
Before creating an app, You need to install it with the below commands
```bat
npm install -g fs-extra
npm install -g create-app-react
```

And create an app with:
```bat
npx create-react-app your-app-name
```

## How to kill client-server-React
Sometimes, we turn off incorrectly the client-server. Then we cannot redeploy with the default port. We need to kill the existing port by [kill-port](https://www.npmjs.com/package/kill-port)
```
npm install --global kill-port
kill-port 3000
```

## How to set up "Story Book" with React
When working on a big project, usually we need to write the document or confluence for our team can update and also follow the new code/ new UI that someone adds to our project. [StoryBook](https://storybook.js.org/) will help us resolve this issue.

1. Open cmd and go to our project on your local

```bat
npm i @storybook/react --save
```

if there's an error related to react version. We get out of it by

```bat
npm i @storybook/react --save --legacy-peer-deps
```

2. Open `package.json` > add the code below:

```json
  //Open storybook on the port 9001 with the config file in the `prj-name/.storybook` 
  "scripts": {
    "storybook": "start-storybook -p 9001 -c .storybook"
  },
```
3. Creat the .storybook folder and a file main.js with the content below

```javascript
// .storybook/main.js

module.exports = {
    addons: ['@storybook/addon-essentials'],
    babel: async (options) => ({
        // Update your babel configuration here
        ...options,
    }),
    framework: '@storybook/react',
    stories: ['../src/**/*.stories.@(js|mdx)'],
    webpackFinal: async (config, { configType }) => {
        // Make whatever fine-grained changes you need
        // Return the altered config
        return config;
    },
};
```
4. Finally, we can open `storybook` with:

```bat
npm run storybook
```

## How to set up "path aliases" in React app
Import without setup "path aliases"

```javascript
import {Button} from './../../../../components/Button'
```

And import with setup "path aliases"

```javascript
import {Button} from '@components/Button'
```

1. Open cmd and go to our project on your local

```bat
npm i @craco/craco --save
```

2. Create `craco.config.js` on the root directory

```javascript
//craco.config.js
const path = require('path');

module.exports = {
    webpack: {
        alias: {
            '@': path.resolve(__dirname, 'src'),
            '@assets': path.resolve(__dirname, 'src/assets'),
            '@components': path.resolve(__dirname, 'src/components/'),
        },
    },
};
```

3. Update `package.json` scripts section by replacing commands for craco instead of react-scripts.

```json
  "scripts": {
    "start": "craco start",
    "build": "craco build",
    "test": "craco test",
    "eject": "craco eject",
  },
```

4. VS Code aliases setup > Create `jsconfig.json` on the root directory

```json
{
    "compilerOptions": {
        "baseUrl": "./",
        "paths": {
            "@/*": [
                "./src/*"
            ],
            "@assets/*": [
                "./src/assets/*"
            ],
            "@components/*": [
                "./src/components/*"
            ],
        },
    },
    "exclude": [
        "node_modules"
    ]
}
```
if your project is using typescript. You need to:
+ Make a file `tsconfig.path.json` on the root project

```json
//tsconfig.path.json
{
    "compilerOptions": {
        "baseUrl": "./",
        "paths": {
            "@/*": [
                "./src/*"
            ],
            "@assets/*": [
                "./src/assets/*"
            ],
            "@components/*": [
                "./src/components/*"
            ],
            ...
        },
    }
}
```

and add it to `tsconfig.json` by 

```json
//tsconfig.json
{
...
  "extends": "./tsconfig.path.json",
...
}
```

## How to use Styled Component with React

[Migrating to styled-components cheatsheet](https://jsramblings.com/migrating-to-styled-components-cheatsheet/)

We can use the dynamic className in Styled Component:

```javascript
export const StyledNavImg = styled.div`
    height: 29px;
    width: 28px;
    align-items: center;
    margin: 0 auto 0 auto;

    ${props => `
        &.${props.className} {
            content: url(${getNavItemImage(props.name).default});
        }

        ${StyledNavLink}.active &.${props.className},
        ${StyledNavLink}:hover &.${props.className} {
            content: url(${getNavItemImage(props.name).active});
        }
    `}
`
```

