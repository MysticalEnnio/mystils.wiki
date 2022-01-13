To use a function of mystils in your code you need to give them the right arguments. <br>
In the prototype is value and then the expected type in brackets. <br>
e.g. `functionName(argument1(type of argument 1), argument2(type of argument 2))`

## Mystils

### Math
| Function | Explenation |
| --- | --- |
| <h5 align="center">`addNumbers`</h5> | Adds all numbers in an array together <br>**Prototype**: `addNumbers(numbers(array))` |
| <h5 align="center">`isNumeric`</h5> | Checks if a input is numeric <br>**Prototype**: `isNumeric(number(string) / numbers(array) / number(number))` |
| <h5 align="center">`rand`</h5> | Returns a random number based on the input <br>**Prototype with 1 argument**: `rand(max(number))` <br>**Prototype with 2 arguments**: `rand(max(number), min(number))` <br>**Prototype with 3 arguments**: `rand(max(number), min(number), precision(number))` |
| <h5 align="center">`getPrc`</h5> | Returns the precision of a given number <br>**Prototype**: `getPrc(number(number))`|
| <h5 align="center">`numBtwn`</h5> | Returns the number between to given numbers <br>**Prototype**: `numBtwn(number1(number), number2(number))` |
| <h5 align="center">`binSearch`</h5> | Returns the index of a given number in an array <br>**Prototype**: `binSearch(numbers(array), toSearch(number))` |
| <h5 align="center">`unique`</h5> | Removes all double items in array and returns unique new array <br>**Prototype**: `unique(array(array))` |
| <h5 align="center">`shuffle`</h5> | Returns shuffled array <br>**Prototype**: `shuffle(array(array))` |
| <h5 align="center">`isPrime`</h5> | Checks if given number is prime <br>**Prototype**: `isPrime(number(number))` |
| <h5 align="center">`replaceUmlaute`</h5> | Replaces all umlaute in an array <br>**Prototype**: `replaceUmlaute(string(string))` |
<!-- | <h5 align="center">``</h5> |  <br>**Prototype**: `` | -->

### Util
| Function | Explenation |
| --- | --- |
| <h5 align="center">`addCss`</h5> | Applies given style to document. Input css needs to be written in gravis ` `` ` <br>**Prototype with 1 argument**: `addCss(css(string(gravis)))` <br>**Prototype with 2 arguments**: `addCss(css(string(gravis)), arguments(object( e.g. {"name": "value"} )))` |
| <h5 align="center">`addJs`</h5> | The same as addCss except that javascript is added |
<!-- | <h5 align="center">``</h5> |  <br>**Prototype**: `` | -->

## Prototype