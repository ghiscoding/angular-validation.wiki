Since version `1.4.11`

For a Custom Validation function (custom rules validation) to work, it is expected that you declare a custom function in your `Controller` which will return a `boolean` or an `Object`. Keep reading below to understand how to code your custom function.

#####Custom Validation function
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
Then calling it inside the DOM with the Directive would be as easy as declaring another Validator inside your validation declaration (see below). For the error message display, it's preferable to deal with it directly inside your defined function (as we just saw on top) and resolve the promise with an object that will include your error message, for example: `deferred.resolve({ isValid: false, message: 'Server error message.'});` You could also use the alternate text but I would suggest not to and instead use the error message in the resolve. Please note that resolving the error message from the server will only show *after* the promise is finished (or should we say resolved), while on the other hand if you decide to use the `alt=`, this message would instead show right away (without waiting for server response) and is most probably not what you want (hence why I said, it's not a good suggestion). 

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
```

####Service
Same thing but your validator rules are defined in the controller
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