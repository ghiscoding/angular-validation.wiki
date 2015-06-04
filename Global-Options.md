To change default options globally, you can use the `$scope.$validationOptions`. These global options can be defined for both the Directive and/or the Service.
```javascript
myApp.controller('Ctrl', function ($scope) {
  $scope.$validationOptions = { 
    debounce: 1500,                // set the debounce globally
    isolatedScope: $scope,         // set which scope Angular-Validation will use, mainly for $validationSummary and checkFormValidity()
    preValidateFormElements: false // pre-validate all form elements, false by default
  }; 
});
```