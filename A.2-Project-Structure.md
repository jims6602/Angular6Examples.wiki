# A.2.1 Folders  
## e2e   (End to End Testing)
End to end testing (E2E) or also known as integration testing is a great way to make sure at a high-level overview that our applications function correctly. Commonly we use E2E tests to help ensure our components are working correctly together to create an entirely functioning feature cohesively. E2E tests are not Unit tests. Unit tests should test a small isolated piece of code while the E2E test is a high-level test of a feature or several interactions. E2E tests are also ideal for making sure critical line of business features such as checkouts and sign-ups are well tested  

## node_modules  
The node_modules directory is only for build tools.

The package.json file in the app root defines what libraries will be installed into node_modules when you run npm install.

Very often with an angular app, on your dev machine or on a build server, you use other Javascript libraries from npm (a node.js package manager) to build your angular app. Tasks can be concatenating resources, using CSS preprocessors like LESS or SASS, minification, replacing of values, etc. etc. The most common tools for managing and running these tasks are called grunt and gulp, which are installed through npm as well.

When you deploy your app, you only distribute the resulting build, not any of the source files or build tools.

## src
Your app lives in the src folder. All Angular components, templates, styles, images, and anything else your app needs go here. Any files outside of this folder are meant to support building your app.  

* **src/app** - holds conponents and module
* **src/asset** - status assets like images files
* **src/environment** - configurations for difference environments. One for the production environment **_environment.prod.ts_** and one for the development environment _**environment.ts**_ .

# A.2.2 Files inside src Folder 

* **favicon.ico** - Favicon is the shortcut from the Favorites icon. It is a small logo found in front of the visited URL, it can be seen in Address Bar, and is used to promote a company or a trademark.  
* **index.html** -  Simple HTML which contains our Angular application. Note we do not have not script or style sheet which is inserted dynamically. 
* **main.ts** - Basically the start point of our application. We are bootstrapping the main module which is called _**AppModules**_
* **polyfills.ts** - Is for import script that is required for running Angular.  
* **styles.css** - The global style sheet
* **test.ts** - Used to set up testing.

# A.2.3 Files Outside src Folder  
* **.angular-cli.json** - Standard Angular configuration file. Most time you do not change this file.  
* **.editorconfig** - If you are working in a team this file make sure all developer editors are set up the same. 
* **.gitignore** - tells git what files to ignore. 
*  **karma.conf.js** - Test runner configuration file. 
* **package.json** - The package manager NPM uses this file to install all of the need packages in the _**node_modules**_ file. The _**devDependencies**_ select in this file is just the packages used on the developer's machine.  
* **protractor.config.js** - Protractor is used for running end to end test for Angular. 
* **tsconfig.json** - Setting for our Typescript compiler to compile your Typescript code into Javascript code. 








  
