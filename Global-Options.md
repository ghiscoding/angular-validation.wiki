To change default options, you can change the `$scope.$validationOptions`, for now only the `debounce` property is used but this might expand in the future. These global options can be defined from both the Directive or the Service.
```javascript
myApp.controller('Ctrl', function ($scope) {
  $scope.$validationOptions = { debounce: 1500 }; // set the debounce globally
});
```