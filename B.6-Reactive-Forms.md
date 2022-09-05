# B.6 Reactive Forms
## B.6.1 Introduction  (Dynamic Forms)
### Benefits
* More control over form structure and behavior  
* Easier to unit test
  
### In this section
* Create controls programmatically 
* Add validation
* Implement custom validation
* Implement asynchronous validation
* Build forms that include an array of objects

## B.6.2 Creating Controls Programmatically 
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.6-abstract-control.PNG" 
alt="Abstract Control" 
height="250px"/> 

[FormControl](https://angular.io/api/forms/FormControl) - This is one of the three fundamental building blocks of Angular forms, along with FormGroup and FormArray. It extends the AbstractControl class that implements most of the base functionality for accessing the value, validation status, user interactions, and events.       

[FormGroup](https://angular.io/api/forms/FormGroup) - A FormGroup aggregates the values of each child FormControl into one object, with each control name as the key. It calculates its status by reducing the status values of its children. For example, if one of the controls in a group is invalid, the entire group becomes invalid.

FormGroup is one of the three fundamental building blocks used to define forms in Angular, along with FormControl and FormArray.

When instantiating a FormGroup, pass in a collection of child controls as the first argument. The key for each child registers the name for the control.

## B.6.3 Reactive Forms Code 

```
<form [formGroup]="loginForm">

<div class="form-group">
   <label for="username">User Name </label>
   <input
            formControlName="username"
            id="username"
            type="text"
            class="form-control">
</div>

<div class="form-group">
    <label for="password">User Password</label>
    <input
            formControlName="password"
            id="password"
            type="text"
            class="form-control">
</div>
<div>
    <button class="btn btn-primary"
               type="submit" (click)="signIn()">Sign In</button>
    <button class="btn btn-primary" (click)="isOn=2" >Sign Up</button>
</div>

</form>
```
_**src/app/app.component.html**_    

```
import { Component, OnInit } from '@angular/core';
import { FormGroup,  FormGrou} from '@angular/forms';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {

  loginForm: FormGroup;
  constructor(private formBuilder: FormBuilder) { }

  ngOnInit(): void {
    this.loginForm = = new FormGroup({
        username: new FormControl(),
        password: new FormControl()
    });
  }
}
```
_**src/app/app.component.ts**_    

```
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

imports:[
    ReactiveFormsModule
]
```
_**src/app/app.module.ts**_   

### Jasmine Code
If you do not import Reactive Forms Module you will get the following error " Can't bind to 'formGroup' since it isn't a known property of 'form' " when you run ng test.      
```
import { TestBed, async } from '@angular/core/testing';
import { RouterTestingModule } from '@angular/router/testing';
import { AppComponent } from './app.component';
import { ReactiveFormsModule } from '@angular/forms';

describe('AppComponent', () => {
  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule,
        ReactiveFormsModule
      ],
      declarations: [
        AppComponent
      ],
    }).compileComponents();
  }));
});
```
_**src/app/app.component.spec.ts**_

## B.6.4 Adding Validation 

```
<div class="form-group">
    <label for="password">User Password</label>
       <input
          formControlName="password"
          id="password"
          type="text"
          class="form-control">

        <div *ngIf="submitted && lf.password.status === 'INVALID'" >
            <div 
                    class="text-danger" 
                    *ngIf="lf.password.errors.required"
             >Password is required.</div>
            <div 
                  class="text-danger" 
                  *ngIf="lf.password.errors.minlength"
            >Password must be at least 6 characters.</div>
        </div>
</div>
```
_**src/app/app.component.html**_

```
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators} from '@angular/forms';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  title = 'Jersey National Bank';
  isOn = 1;
  submitted = false;

  loginForm: FormGroup;
  constructor(private formBuilder: FormBuilder) { }

  ngOnInit(): void {
    this.loginForm = this.formBuilder.group({
      username: ['', Validators.required],
      password: ['', [Validators.required, Validators.minLength(6)]]
    });
  }

  // convenience getter for easy access to form fields
  get lf() { return this.loginForm.controls; }

  signIn() {
    this.submitted = true;
    if (this.lf.username.status === 'INVALID') {
      console.log('User Name Errors: ' + JSON.stringify(this.lf.username.errors));

    }
    if (this.lf.password.status === 'INVALID') {
      console.log('Password Errors: ' + JSON.stringify(this.lf.password.errors));
    }
  }

  signUp() {
    this.isOn = 1;
  }
}
```
_**src/app/app.component.ts**_

## B.6.5 Implementing Custom Validation    
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/Angular6Examples/B.6-custom-validation.PNG" 
alt="custom-validation" 
height="250px"/>

```
<div *ngIf="submitted && lf.username.status === 'INVALID'" >
            <div class="text-danger"
                *ngIf="lf.username.errors.cannotContainSpace"
             >User Name cannot contain space.</div></div>
```
_**src/app/app.component.html**_

```
  ngOnInit(): void {
    this.loginForm = this.formBuilder.group({
      username: ['', Validators.required],
      password: ['', [Validators.required, Validators.minLength(6)]]
    }, {
      validator: CannotContainSpace('username')
    });
  }
```
_**src/app/app.component.ts**_

```
import { FormGroup } from '@angular/forms';

// custom validator to check string does not contains a space
export function CannotContainSpace(controlName: string) {
  return (formGroup: FormGroup) => {
    const control = formGroup.controls[controlName];
    // set error on control if validation fails
    if (control.value.indexOf('') >= 0) {
      control.setErrors({cannotContainSpace: true});
    } else {
      control.setErrors(null);
    }
  };
}
```
_**src/app/custom.validator.ts**_     

