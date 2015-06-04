To change default options globally, you can use the `$scope.$validationOptions`. These global options can be defined for both the Directive and/or the Service.

######Directive/Service
```javascript
myApp.controller('Ctrl', function ($scope) {
  $scope.$validationOptions = { 
    // set the debounce globally
    debounce: 1500,

    // set which scope Angular-Validation will use, mainly for $validationSummary and checkFormValidity()
    isolatedScope: $scope,         

    // pre-validate all form elements, false by default
    preValidateFormElements: false 
  }; 
});
```