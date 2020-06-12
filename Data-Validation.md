#  Data Validation

## How it works
code:
[`comparison operators`](https://www.w3schools.com/jsref/jsref_operators.asp)
[`isNaN()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN)
***
I had to create a variable that's called `isValid` that holds a boolean value of true. This is going to be used as a flag that we will use to check the data to make sure it is valid. If an entry triggers one of the error messages the flag will be set to false in that statement.

The data validation uses conditional if-else if-else statements that check the entries for different criteria. For example, The first statements checks to see if the data are numbers by using the `isNaN()` method and we also use the comparison operators to make sure our values are not less than or equal to 0. If these return false, the proper error message will be displayed next to the input box it belongs to. Each of these conditional statements has an else statement that clears the error messages when the data is valid. Inside the conditional statements except for the else statements, we have set the value of the `isValid` variable to false. This is how the last if statement will check to see if it is good to proceed.

The last if statement, reads like so, if the isValid variable is true then the value of the element with the id of mpg is going to be the value returned by the `calculateMPG(miles,gallons)` function expression.
