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

I had to do some experimenting with the text boxes to get them to line up, all this is guess work and looking up examples online on how to align labels and text boxes.

## The JavaScript
To start