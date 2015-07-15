Since version `1.3.35`

With Angular-Validation you can also use custom regular expression, there is no limitation on this validator itself and you can even use the pipe `" | "` inside the regular expression without being scared of interfering with the other validation filters. The only thing required, is to prefix the validator with `pattern=` and then add your regular expression pattern and at the end use `:alt=` to provide an alternate text for showing the error message. There is also no need to escape anything, just use regular regular expression and you're good to go.

######Examples
```html
<input type="text" name="datecode" 
    validation="pattern=/^(0[9]|1[0-9]|2[0-9]|3[0-9])(5[0-2]|[0-4][0-9])$/:alt=Pattern must be YYWW" />

<!-- you can also mix it with other validators -->
<input type="text" name="datecode" 
    validation="alpha|exact_len:4|pattern=/^(0[9]|1[0-9]|2[0-9]|3[0-9])(5[0-2]|[0-4][0-9])$/:alt=Pattern must be YYWW|required" />

<!-- more complicated expression to get a first & last name -->
<input type="text" name="fullname"
    validation="alpha_dash_spaces|pattern=/(\w+)\s(\w+)/:alt=You must provide your full name|required" />
```

######Test your RegExp before adding it to Angular-Validation
To be sure of your regular expression, you could test it prior to add it as a validation
```javascript
// pattern accepting 2 words separated by a space (example a person full name)
var pattern = /(\w+)\s(\w+)/;
var result1 = pattern.test("John Smith");   // will return True
var result2 = pattern.test("JohnSmith");    // will return False
```

######Add it as a validation
Alright we tested it, let's use it
```html
<input type="text" name="fullname" 
    validation="pattern=/(\w+)\s(\w+)/:alt=You must provide your full name|required" />
```

####Important Note
######Deprecated
[Previous (regex) implementation](/ghiscoding/angular-validation/wiki/Regular-Expressions-(Regex)) of `regex: ... :regex` validator has been deprecated but it's still part of Angular-Validation, so don't be afraid it won't break your code even if you keep old implementation.
######Why?
The usage of it was different and was requiring to escape everything, provide an error message directly inside the validator and was not close enough to regular expression to my taste. 
######Suggestion
So I strongly suggest you to update your code and use the new `pattern=` validator, you will gain in term of how easy it is to add custom regular expression... but don't being afraid, your code still work with old implementation. It's just a suggestion ;)