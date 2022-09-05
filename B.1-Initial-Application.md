# B.1.1 Initial Application

1. Create Angular application   
```
AngularExamples$ng new jersey-bank
```
2. Change Directory   
```
AngularExamples$ cd jersey-bank/ 
```
3. Start web server
```
jersey-bank$ng serve
```
You can reach the app at http://localhost:4200/   

You will see the Angular Start Page   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.1-angular-start-page.PNG" 
alt="Angular Start Page" 
height="300px"/>

# B.1.2 Adding Bootstrap 4   

1. Change directory into the project folder    
```
AngularExamples$ cd jersey-bank/
```
 2. Download the Jquery and popper.js dependencies for Bootstrap    
```
jersey-bank$ npm install jquery popper.js --save
```
3. Install Bootstrap  
```
jersey-bank$npm install bootstrap
```
4. Import Query, Popper, and Bootstrap in the **angular.json** file    
```
            "styles": [
              "src/styles.css",
              "./node_modules/bootstrap/dist/css/bootstrap.min.css"
            ],
            "scripts": [
              "./node_modules/jquery/dist/jquery.min.js",
              "./node_modules/popper.js/dist/popper.min.js",
              "./node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]
```
_**angular.json**_

5. Restart your server   
```
jersey-bank$ Ctrl+c
jersey-bank$ ng serve -o
```
You will see the website layout change    
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.1-install-bootstrap.PNG" 
alt="Install Bootstrap" 
height="300px"/> 