Angular-Validation is using the `$touched` property for showing/hiding the errors, so if you want to reset your form then you should call the `$setUntouched()` on your Form and you probably want to use the `$setPristine()` as well. As shown in the [Angular Guide](https://docs.angularjs.org/guide/forms), you can do the following

HTML
```html
<input type="button" ng-click="reset(form)" value="Reset" />
```
Javascript (inside Controller)
```javascript
$scope.reset = function(form) {
    if (form) {
      form.$setPristine();
      form.$setUntouched();
    }
    $scope.user = angular.copy($scope.master);
};
```