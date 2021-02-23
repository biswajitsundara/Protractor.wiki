When we talk about automating the web application. The first question that comes to mind is how to start the browser and how to locate the UI elements. In selenium we will have to instantiate the webdriver, but how do we do it in Protractor?

## How to Start Browser
* `browser` is a global variable in Protractor API
* We don't have to do anything, just use browser in the `it` block and Protractor recognizes it as the browser driver
* Simply use `browser.get('https://')` to open any URL
* If you are wondering, how can we set which browser to use then that's handled in `conf.js` settings