Since version `1.4.14`

Validation Callback are useful when you want to run extra piece of code but only after the Validation is over. 

Oh but wait a minute...
* But why do we need that? 
* Shouldn't the Validation be super fast anyway? 

The answer is yes but no. The validation when it runs is indeed super fast but the problem is that `Angular-Validation` has a `debounce` of 1 sec by default. The debounce basically waits for the user inactivity before doing any kind of validation. So the `validation-callback` will help counter this problem. 

Internally the `validation-callback` is connected a promise, it basically resolves whenever the validation is finished. 

####Defining your Custom Validation function
Please note that there is 2 ways of defining a custom error message that will be displayed if an error occur.

1. Use the `:alt=` (alternate text) message through the validator, example: `validation="custom:myValidation:alt=Custom error"`
2. Or define error message directly inside the custom function by returning an object instead of a boolean, example: `myValidation() { return { isValid: false, message: 'custom error' }; }`

The custom function declared in your controller could look like this.
```javascript
vm.myCustomValidation1 = function() {
    var isValid = false;

    if(vm.model.input1 === "abc") {
      isValid = true;
    }

    // you can return a boolean for isValid or an objec (see the next function)
    // for this to work, you NEED to use the :alt= inside your validator
    return isValid;

    // or returned as an object if you want to include the custom error message
    // this mean that you returning the error message here INSTEAD of the :alt= 
    return { isValid: false, message: 'custom error' };
  }
```

####Directive
```html
<!-- defining the remote function call by using `custom:` -->
<input type="text" class="form-control"
            name="input1"
            ng-model="vm.model.input1"
            validation="custom:myCustomValidation|required" />

<!-- or if you use the Controller As alias -->
<input type="text" class="form-control"
            name="input1"
            ng-model="vm.model.input1"
            validation="custom:vm.myCustomValidation|required" />

<!-- using `:alt=` alternate text as error message -->
<input type="text" class="form-control"
            name="input1"
            ng-model="vm.model.input1"
            validation="custom:vm.myCustomValidation:alt=Custom error message|required" />

<!-- You can combine that with other validators as well -->
<input type="text" class="form-control"
            name="input1"
            ng-model="vm.model.input1"
            validation="alpha|min_len:2|custom:vm.myCustomValidation|required" />

<!-- we could also pass argument(s) to the function -->
<input type="text" class="form-control"
            name="input1"
            ng-model="vm.model.input1"
            validation="custom:vm.myCustomValidation($index)|required" />

```

####Service
Same thing, except that your validator rules are defined in the controller
```javascript
// inject the validationService inside your Controller
myApp.controller('Ctrl', function ($scope, validationService) {
  // start by creating the service
  var vs = new validationService({ controllerAs: vms });

  vs.addValidator({
    elmName: 'input1',
    scope: $scope,
    rules: 'custom:myCustomValidation|required'
  });

  // or if you use the ControllerAs vm alias
  // rules: 'custom:vm.myCustomValidation|required'

  // or combine it with multiple validators
  vs.addValidator({
    elmName: 'input1',
    scope: $scope,
    rules: 'alpha|min_len:2|custom:myCustomValidation|required'
  });

  // or make it on a 1 line
  vs.addValidator('input1', 'alpha|min_len:2|custom:myCustomValidation|required');
});
```

For a complete test case example, you could also look at my code sample in my folder [more-examples/customJavascript](https://github.com/ghiscoding/angular-validation/tree/master/more-examples/customJavascript)