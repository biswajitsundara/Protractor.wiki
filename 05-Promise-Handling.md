Protractor scripts are developed in Java Script and Type Script and both languages are asynchronous in nature and that brings a challenge in automation. <br>Refer [Java Script Promise](https://github.com/biswajitsundara/JavaScript/wiki/14-Promise-Handling)

## Promise Handling in Protractor
* **SELENIUM_PROMISE_MANAGER: false** is the switch to enable/disable the control flow(promise) implemented by Protractor. Before ES6, Javascript had not supplied native promise API and protractor implemented the promise and promise management (called control flow) by itself. This is out dated now and we should not use it.
* All the actions performed on the browser (like click, enter text) etc are taken care by the Protractor API and we won't have synchronization issue, however when we take something out of the browser like getText() or getTitle() then we need to handle the promise else we won't get the accurate result.
* Use the promise handling of `then()` or `async/await`

## Protractor Code (Without Promise Handling)
This will print the text as undefined.
<pre>
it('should have a title', function() {
    browser.get('http://juliemr.github.io/protractor-demo/');
    const text= element(by.css('h3')).getText();
    console.log('text--->'+text);     
});
</pre> 

## Protractor Code (With Promise Handling)
<pre>
it('should have a title', function() {
    browser.get('http://juliemr.github.io/protractor-demo/');
    element(by.css('h3')).getText().then((text)=>{
    console.log('text--->'+text);  
    })   
});
</pre>

Reference
* https://spin.atomicobject.com/2014/12/17/asynchronous-testing-protractor-angular/
* https://www.sohamkamani.com/blog/2016/03/14/wrapping-your-head-around-async-programming/
* https://bridge360blog.com/2015/05/05/improving-protractor-tests-using-shared-functions-and-promises/