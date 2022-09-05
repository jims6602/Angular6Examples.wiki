# Routing and Navigation    
  
# B.3.1 Routing in a Nutshell   

## Modules in Angular   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.3-modules-in-angular.PNG" 
alt="Modules In Angular" 
height="300px"/> 

# B.3.1.1 Configure the routes   

When you click on the on the Branch Locations the branch address will appear next login panel.    

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.3-Branch-Locations-Hyper.png" 
alt="Branch Locations Hyper" 
height="300px"/> 

First, you have to add path and component to the routing array.    
```
    RouterModule.forRoot([
      {
        path: 'app-locations',
        component: LocationsComponent
      },
    ])
```
_**src/app/app.module.ts**_   

Bellow is the navigation bar. See to router Link is set to _**app-lacations**_.    
```
<nav class="site-header sticky-top py-1 navbar-light bg-light">
 <div class="container d-flex flex-column flex-md-row justify-content-between">
  <a class="py-2 d-none d-md-inline-block" 
              routerLink="app-locations"
   >Branch Locations</a>
 </div>
</nav>
```

_**src/app/app.component.html**_     

The router-outlet is where the branch address will go on the webpage.   
```
      <div class="container">
        <router-outlet> </router-outlet>
      </div>
```
_**src/app/app.component.html**_  

# B.3.4 Show and Hide Components     

When you click the _**Sign Up Button**_  then Sign Up Screen will appear will all the fields the users have the fill out. After the user is finish fill out the form they click the _**Finish Button**_ to go back to the Login Screen.       

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.3-Hide-and-Show-SignUp.png" 
alt="Hide-and-Show-SignUp" 
height="500px"/> 

```
<div>
    <button class="btn btn-primary" type="submit" 
                        (click)="signIn()"
     >Sign In</button>
    <button class="btn btn-primary" (click)="isOn=2" >Sign Up</button>
</div>

      </div>

      <div id="signUp" 
           *ngIf="isOn==2" 
      class="container">

```
_**src/app/app.component.html**_     

```
  signUp() {
    this.isOn = 1;
  }
```
_**src/app/app.component.ts**_   
