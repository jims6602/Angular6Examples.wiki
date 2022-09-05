# A.3.1 Hard Coding Rest API

## A.3.1.1 Creating Seed File and Object    

```
export class Address {

  private _id:number;
  private _street: string;
  private _city:string;
  private _state:string;
  private _zip:string;
  private _branchName:string;

  constructor(id: number, street: string, city: string, 
              state: string, zip: string,branchName) {
    this._id = id;
    this._street = street;
    this._city = city;
    this._state = state;
    this._zip = zip;
    this._branchName= branchName
  }
 /* getter and setters*/
}
```
_**src/models/address.ts**_    

```
import { Address } from './address';

export class Employee {

  private _id: number;
  private _name_first: string;
  private _name_last: string;
  private _phone_number:string;
  private _address: Address;

  constructor(id: number, name_first: string, name_last: string,
              phone_number:string, address: Address) {
    this._id = id;
    this._name_first = name_first;
    this._name_last = name_last;
    this._phone_number = phone_number;
    this._address = address;
  }
 /* getter and setters*/
}
```
_**src/models/employee.ts**_

Seed the Address and Employee with Fake Data  

```
import { Address } from './address';
import { Employee } from './employee'

export class RepresentativeDO {

  private _representatives : Employee[];
  private _location: Address[];

  constructor(){

    this._location = [
      new Address(1,'80 South 8th St ','Minneapolis','MN','55402','midwestern'),
      new Address(2,'3880 Roswell Rd NE','Atlanta','GA','30342','southern')
    ];

    this._representatives = [
      new Employee(1, 'Mahesh', 'Williams','(612) 667-4018',this._location[1]),
      new Employee(2, 'Krishna', 'Davis','(404) 231-4100', this._location[2])
    ];
  }

  get representatives(): Employee[] {
    return this._representatives;
  }

  set representatives(value: Employee[]) {
    this._representatives = value;
  }

  get location(): Address[] {
    return this._location;
  }

  set location(value: Address[]) {
    this._location = value;
  }
}
```
_**src/models/representativeDO .ts**_



## A.3.1.2 Add lookup methods into Seed Class   
I going to create a main method to write and test the new Seed Methods. Then I am going run the main_representative method with NodeJS. By using Seed File you are keeping the population of your Object outside of your sources code.    

## Changing the Folder Path   
```
cd C:\Users\john_\OneDrive\Documents\GitHub\AngularExamples\jersey-bank\src\models
```

## Continuous Transcompiles Typescript to Javascript
By adding the watch option the files will be continuous transcompiled your code in the command line
```
models$tsc --w
```

## Run Javascript in the command line
``` 
models$node main_represetative
```
Testing the findAll method by running main_represetative
```
// findAll() – get an Iterable of all available entities in database
console.log('findAll() ***** \n');
let employees: Employee[];
employees = represent.findAll();
```
_**src/models/main_representative.ts**_

Getting all the employees in the database      
```
  findAll(): Employee[] {
    return this._representatives;
  }
```
_**src/models/representativeDO.ts**_    

## A.3.1.3 Using the Fake Rest API       
```
import { Component, OnInit } from '@angular/core';
import { RepresentativeDO } from '../../../models/representativeDO';
import { Employee } from '../../../models/employee';

@Component({
  selector: 'app-customers-representative',
  templateUrl: './customers-representative.component.html',
  styleUrls: ['./customers-representative.component.css']
})
export class CustomersRepresentativeComponent implements OnInit {

  representatives: Employee[];

  constructor() {
    const _representative = new RepresentativeDO();

    this.representatives = _representative.getAll();
  }
  ngOnInit() {}
}
```
_**src/app/customer-services/customers-representative/customers-representative.component.ts**_

# A.3.2 Using Online Website as Fake Rest API

JSONPlaceholder is a free online REST API that you can use whenever you need some fake data. 
It's great for tutorials, testing new libraries, sharing code examples, ...   

[jsonplaceholder](http://jsonplaceholder.typicode.com/)   

# JSONPlaceHolder   

![consuming-architecture](https://github.com/jims6602/ImageForWiki/blob/main/AngularExamples/A.3.2consuming-architecture.PNG)   

[JSONPlaceholder](http://jsonplaceholder.typicode.com/)  - Fake Online REST API for Testing and Prototyping 

![jsonplaceholder](https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/A.3-jsonplaceholder.PNG)    

# Getting Data  
Looking at the response object   
![comsuming-response-object](https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/A.3-comsuming-response-object.PNG)  

File Name: app.module.ts  
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import {  HttpModule } from '@angular/http';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    HttpModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```  

File Name: posts.component.ts
```
import { Component } from '@angular/core';
import {  Http } from '@angular/http';

@Component({
  selector: 'posts',
  templateUrl: './posts.component.html',
  styleUrls: ['./posts.component.css']
})
export class PostsComponent {
    posts: any[];
    constructor( http: Http){
       http.get('http://jsonplaceholder.typicode.com/posts' ) 
         .subscribe( response => {
            this.posts = response.json();
         });
    }
}
```
File Name: posts.component.html
```
<ul class="list-group">
    <li
        *ngFor="let post of posts"
        class="list-group-item">
        {{ post.title}}
    
    </li>
</ul>
```
   
![consuming-posts-html](https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/A.3-consuming-posts-html.png)    
 

# A.3.3 Using a local code of Server-JSON as Fake Rest API      

   
   



  