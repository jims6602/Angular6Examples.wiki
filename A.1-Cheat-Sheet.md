# A.1.1 Git Bash
## Change Directory
`cd <path>`  

`cd /c/Users/john_/OneDrive/Documents/GitHub/AngularExamples`  

# A.1.2 Node.JS NPM  
## Install Angular Global  

`npm install -g @angular/cli`

# A.1.3 Angular 6 
## Checking version number of Angular

`ng --version`

## Create a new app
Create a new angular application with the default styling option CSS.  
`ng new <app-name> `  

`AngularExamples$ng new jersey-bank`  

## Build and start the app
Build the app and start it as a web server.  
You can reach the app at http://localhost:4200/

`jersey-bank$ng serve`  

## Adding Component  
`ng g c <component-name>`  

`jersey-bank$ ng g c course`  
`CREATE src/app/course/course.component.html (25 bytes)`  
`CREATE src/app/course/course.component.spec.ts (628 bytes)`  <-For Unit Testing   
`CREATE src/app/course/course.component.ts (269 bytes)`  
`CREATE src/app/course/course.component.css (0 bytes)`   
`UPDATE src/app/app.module.ts (396 bytes)`   

## Adding Services 
`ng g c <service-name>`  

`jersey-bank$ ng g s email`  
`CREATE src/app/email.service.spec.ts (328 bytes)`  
`CREATE src/app/email.service.ts (134 bytes)`   

## Generate component in a specific folder     

`ng g component <specific-folder-name>/<new-component-name>`

```
jersey-bank$ng g component customer-services/customers-representative
CREATE src/app/customer-services/customers-representative/customers-representative.component.html (43 bytes)
CREATE src/app/customer-services/customers-representative/customers-representative.component.spec.ts (748 bytes)
CREATE src/app/customer-services/customers-representative/customers-representative.component.ts (340 bytes)
CREATE src/app/customer-services/customers-representative/customers-representative.component.css (0 bytes)
UPDATE src/app/app.module.ts (1930 bytes)
```




