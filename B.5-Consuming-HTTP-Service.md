# Consuming HTTP Services

# B.5.1 Introduction  

## In this section...   
* Perform CRUD operations (Created, Read, Update and Delete)    
* Extract a reusable data service
* Property handle different kinds of errors
* Build applications with proper separation of concerns

## B.5.2 Read Data   

```
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-locations',
  templateUrl: './locations.component.html',
  styleUrls: ['./locations.component.css']
})
export class LocationsComponent implements OnInit {

  branches: any;

  constructor(private http: HttpClient) {
  }

  ngOnInit() {

    this.http.get( 'http://localhost:3011/branch' )
      .subscribe( (data) => {
        console.log(data);
        this.branches = data;
      });
  }

}
```
_**src/app/locations/locations.component.ts**_

```
<ul *ngFor = "let branch of branches">
  <li>
    <table>
      <tr>
        <td colspan="4">{{branch.branch_name}} </td>
      </tr>
      <tr>
        <td colspan="4">{{branch.address1}} </td>
      </tr>
      <tr>
        <td colspan="4">{{branch.address2}} </td>
      </tr>
      <tr>
        <td >{{branch.city}}</td>
        <td >, </td>
        <td >{{branch.state}}</td>
        <td >{{branch.zip_code}}</td>
      </tr>
      <tr>
        <td colspan="4">{{branch.phone_number}} </td>
      </tr>
    </table>

  </li>
</ul>
```
_**src/app/locations/locations.component.html**_
