
#####Code Sample
This only work with the Directive for now.
######Directive (html)
HTML Code
```html
<!-- Example with ngTagsInput addon -->
<tags-input name="input1"
            ng-model="vm.tags1"
            validation="in_list:Tag4,Tag5|required"
            validation-array-objprop="text">
</tags-input>
```
JavaScript Code
```javascript
myApp.controller('Ctrl', ['validationService', function (validationService) {
  var vm = this;
  var myValidation = new validationService({ controllerAs: vm, formName: 'vm.test' });

  vm.tags1 = [
    { id: 1, text: 'Tag1' },
    { id: 2, text: 'Tag2' },
    { id: 3, text: 'Tag3' }
  ];
```