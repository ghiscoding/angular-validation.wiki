From the example displayed, I introduce the custom regular expression, there is no limitation on regex itself and you can even use the pipe `" | "` within it and not being scared of interfering with the other validation filters. The only thing required is to prefix the validator with `patter=` and then add your regular expression pattern and finally use at the end `:alt=` to provide alternate text. There is also no need to escape anything, just use regular regular expression and you're good to go.

######Example
```html
<input type="text" validation="pattern=/^(0[9]|1[0-9]|2[0-9]|3[0-9])(5[0-2]|[0-4][0-9])$/:alt=Pattern must be YYWW" />

<!-- you can also mix it with other validators -->
<input type="text" validation="alpha|exact_len:4|pattern=/^(0[9]|1[0-9]|2[0-9]|3[0-9])(5[0-2]|[0-4][0-9])$/:alt=Pattern must be YYWW|required" />

<!-- 
```


```javascript
// pattern accepting 2 words separated by a space (example a person full name)
var pattern = /(\w+)\s(\w+)/;

// converting the pattern to a string and escaping it will be
var pattern = "(\\w+)\\s(\\w+)";
var re = new RegExp(pattern);
```

######Test your RegExp before adding it to Angular-Validation
To be sure of your regular expression, you could test it prior to add it as a validation
```javascript
// pattern accepting 2 words separated by a space (example a person full name)
var regex = new RegExp("^(\\w+)\\s(\\w+)$");
var result1 = regex.test("John Smith");   // will return True
var result2 = regex.test("JohnSmith");    // will return False
```

######Add it as a validation
Alright we tested it, it works so let's use it
```html
<input type="text" name="fullname" 
    validation="regex:Firstname Lastname:=^(\\w+)\\s(\\w+)$:regex|required" />
```