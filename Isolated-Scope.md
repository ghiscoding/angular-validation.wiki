When you have an isolated scope or when you simply do not know which scope holds your complete Form object. This is especially true when you create a dynamic Form or when you create a Form inside a Modal Window.

The problem is more obvious when you want to run the `checkFormValidity()` or get the `$validationSummary`. 

The way to go around this is to alternatively pass your own isolated scope to the Angular-Validation through the global options.

####Directive
Change the Angular-Validation default options
```javascript
myApp.controller('Ctrl', function ($scope) {
  $scope.$validationOptions = { isolatedScope: yourScope }; 
});
```

####Service
From the Service you can also change it the following way.
P.S. This only works when all your elements have been defined by the Angular-Validation Service
```javascript
myApp.controller('Ctrl', function ($scope) {
  // start by creating the service
  var myValidation = new validationService();

  // set property of preValidateFormElements (false by default)
  myValidation.setGlobalOptions({ scope: $scope, isolatedScope: yourScope });

  // for the Service you could also directly use the scope property
  // so this would also work
  myValidation.setGlobalOptions({ scope: yourScope });
});
```
