## Global Options
To change default options, you can change the `$scope.$validationOptions`, for now only the `debounce` property is used but this might expand in the future.
```javascript
myApp.controller('Ctrl', function ($scope) {
  $scope.$validationOptions = { debounce: 1500 }; // set the debounce globally
});
```