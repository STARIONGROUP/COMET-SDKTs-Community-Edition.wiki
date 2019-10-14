# Environment setup
CDP4-SDKTs Community Edition is a Typescript module usable by both JavaScript developers and TypeScript developers. In order to be able to develop it the following is required:
* install Node.js (please install from [here](https://nodejs.org/en/download/) and check that it is successfully installed by executing `node -v` and `npm -v`)
* install all dependencies by running `npm install` from the project's folder
* optional - install your favourite IDE. There are a lot of free and commercial tools and you are free with your choice. The IDEs mostly used by the team are [Visual Studio](https://code.visualstudio.com/download) (free) and [WebStorm](https://www.jetbrains.com/webstorm/download/#section=windows) (commercial)

# Common commands
* `npm run build` - compile the module. Alternatively it can be achieved by running `tsc` command
* `npm start` - run tests constantly on every code change
* `npm run test` - run tests only once
    
# Publishing the module to NPM
* create an npm account [here](https://www.npmjs.com)
* join rheagroup organization and get the priveledge to publish for this organization (for details contact  s.gerene@rheagroup.com)
* login to your npm account on your computer by executing `npm login` (basically needs to be done only once)
* make sure tests pass
* increase the version of the module in `package.json` file `version` property
* compile the module
* publish the compiled module by executing `npm publish`

