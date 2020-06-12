# Welcome to the mpgApplication wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title>MPG Application</title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html document contains the HTML and Javascript code for the project. There is also a link to the css for the page. In the head section you will find the meta elements, title element, link element and finally the script element that allows the use of JavaScript.

 Following the head element is the body element which contains the contents of the page. Within the body element there is a main element and an h1 element.

 Lastly, the labels and text fields for the miles, gallons, miles per gallon, and the calculate button are coded with <br> elements in-between to create line breaks. In these elements you will find that each element has an attribute or two with values. The most important one here is the disabled attribute on the MPG text box because it disabled the text box so the user can't edit it.

## The CSS
**code:**
[`*`](https://www.w3schools.com/cssref/sel_all.asp)
[`CSS Box Model`](https://www.w3schools.com/css/css_boxmodel.asp)
***

The CSS begins with the `*` selector, I used this to set the padding and margin of all elements to 0 so I could have more control over the style and keep it consistent among browsers. I am not too worried about the CSS just because this project is more about JavaScript so styling will be kept to a minimum.

Following the `*` selector I applied styles to the body, main element, h1 element, label element and input element. By looking at the CSS we can see that I changed fonts, colors, backgrounds, padding, alignments and width etc..


## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`toFixed()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)
[`parseFloat()`](https://www.w3schools.com/jsref/jsref_parsefloat.asp#:~:text=The%20parseFloat()%20function%20parses,number%2C%20not%20as%20a%20string.)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
***

The JavaScript is embedded in the head section inside a script element. At first you will see the `use strict` directive which makes it easier to write secure JS code by throwing errors. For example, with strict mode you cannot use variables that have not been declared. Following the strict directive is a function expression that returns the id of an element. I used this because it is easier to type $ instead of document.getElementById() each time I wanted to get the id of an element.

Next, we have the function expression that calculates the MPG. This function takes two arguments one for miles and one for gallons. Then to get the mpg we have to divide the miles by the gallons used and store the result in a variable. Next, we need to account for decimal places so we need to round the result to one decimal place. To do that, we needed to apply the `tofixed()` method of the number object to the mpg variable and store that result in another variable. Lastly, we need to return the mpg value otherwise the function expression will not return a value and the result will be undefined.

The following function expression will process the entries that the user inputs after pressing the calculate button.Inside this function, we will first need to grab the values of the miles and gallons text boxes by referencing their ids. After we have the values we will need to use the `parseFloat` method to convert the the string that is passed into it to a number and store them in variables.

Next, we need to make sure that the entries are numbers by using an if statement that uses the isNaN function to check that the variables are indeed numbers. If they are numbers the if block will be passed over and the else block will execute. Inside this else block we using the return value from the calculate function to populate the mpg value in our html text box.

Finally, we have our onload event handler which attaches our processEntries function to the calculate button in our html and we also add focus to the miles textbox when the page is loaded.