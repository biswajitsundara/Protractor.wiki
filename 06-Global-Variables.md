When we talk about automating the web application. There are basically two initial steps start the browser and locate the element before performing any action. Protractor API has made `browser` and `element` objects as global and its directly imported to the `spec` file.

## Browser
* `browser` is a global variable in Protractor API
* We don't have to do anything, just use browser in the `it` block and Protractor recognizes it as the browser driver
* If you are wondering, how can we set which browser to use then that's handled in `conf.js` settings
* This is like `driver` object of selenium
* <b>Example:</b> `browser.get('https://')` to open any URL

## Element
* `element` is a global variable in Protractor API
* It's a helper function for finding and interacting with DOM elements of the page.
* The function uses locator strategy as the argument
* This is like `findElement` of selenium
* <b>Example:</b> `element(by.css('a'))` 

## By
* `by` is a global variable in Protractor API
* It's a collection of locator strategies to identify elements in DOM
* <b>Example:</b> `element(by.id('uname'))` 


<br><br>Reference
<br>https://www.protractortest.org/#/api-overview