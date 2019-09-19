# NO LONGER VALID. It is just for history perspective if CDP4-SDKTs was an Angular library
# Initial setup
Looking into different available soultions how to prepare cdp4-sdkts package for publishing on NPM and what kind of structure the project should have it was decided to use available tools from Angular, because it is the main target framework of this project.
As of 02 September 2019 the current version of Angular is 8. There is a simplified way to build a library with Angular CLI from version 6.
The whole process of the initial project setup and publishing looks like the following:
* install [Angular CLI](https://cli.angular.io/) by executing:

`npm install -g @angular/cli`

* create the app and enter the main folder:

`ng new cdp4-sdkts-app`

`cd cdp4-sdkts-app`

* create a library:

`ng generate library cdp4-sdkts`

* build the library:

`ng build cdp4-sdkts`

This command compiles the library code and dependencies and creates bundles and modules following the [Angular Package format](https://docs.google.com/document/d/1CZC2rcpxffTDfRDs6p1cfbmKNLA6x5O-NtkJglDaBVs/edit) and writes it under dist directory.

* login into your npm account:

`npm login`

It will ask for your username, password and public e-mail.

* enter the folder with the built library and publish it:

`cd dist/cdp4-sdkts`

`npm publish`

It will publish the library under you account and will be available on NPM. To add it to the organization please go to the organization -> Teams tab and on the required team row press Packages button and add an existing package that was created before.

That is it for the initial project setup.