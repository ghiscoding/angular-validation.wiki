Since version `1.3.36`

The library now also support the `ControllerAs` syntax, so there is no need to specify the `$scope` anymore, however you will need use the `validationService` to specify the `ControllerAs` inside the Angular-Validation global options. It is very important that you declare and set your global validation options **before** any function declaration else it will fail. For more details on the other available global options, please refer to the [Wiki - Global Options](/ghiscoding/angular-validation/wiki/Global-Options)

From the [Live Plunker Demo](http://plnkr.co/jADq7H) you can see the `ControllerAs` in action on the `2 Forms` page (just click on the type "2 Forms")

####Directive/Service
```javascript
// inject the validationService inside your Controller
myApp.controller('Ctrl', function ($scope, validationService) {
  var vm = this;

  // declare the Angular-Validation global options BEFORE the functions declaration
  var myValidation = new validationService({ controllerAs: vm });

  // OR you could also do it in 2 lines
  var myValidation = new validationService();
  myValidation.setGlobalOptions({ controllerAs: vm });

  // then after, you can declare your functions
  vm.submit = function () {
     // and use the myValidation Service object previously created outside of this function
     myValidation.checkFormValidity(vm.myform);
});
```

####This would FAIL
The following code would would **fail** because the Directive already processed the validation before reaching your function and getting the controllerAs is already too late.
```javascript
// inject the validationService inside your Controller
myApp.controller('Ctrl', function ($scope, validationService) {
  var vm = this;

  // then after, you can declare your functions
  vm.submit = function () {
     // and use the myValidation Service object previously created outside of this function
     myValidation.checkFormValidity(vm.myform);

     // calling the controllerAs here would would FAIL, it's too late in the process
     new validationService({ controllerAs: vm }).checkFormValidity(vm.myform);
  }
});
```