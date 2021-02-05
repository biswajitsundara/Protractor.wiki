Protractor scripts are developed in Java Script and Type Script and both languages are asynchronous in nature and that brings a challenge in automation.

## What is Synchronous and Asynchronous 
Synchronous code is executed in sequence – each statement waits for the previous statement to finish before executing. For example Java code languages are synchronous and it executes line by line.
<br><br>
Asynchronous code doesn't wait. If it calls a method and the statements are getting executed, it will not wait for the method to complete and start executing other methods. Java Script/ Type Script codes are asynchronous and it doesn't execute in sequence.
<br><br>
The asynchronous nature has a purpose, if we talk about web page rendering then asynchronous calls really help. Means it starts loading the components one after another but doesn't wait for one component to finish loading before starting to load another. 
<br><br>
However when it comes to automation script design, it's a challenge. If the methods for page2 are invoked before executing the methods for page1 then the script is going to fail.
 
## What is Promise
Promise is an approach if used will ensure that the control doesn't move to another method before executing the current method. Going little deeper, Promise is an object and the execution will not move further until the promise is resolved. A Java Script/ Type Script promise has two properties : **state** and **result **
* While a Promise object is "pending" (working), the result is undefined.
* When a Promise object is "fulfilled", the result is a value.
* When a Promise object is "rejected", the result is an error object.

## Promise Syntax
<pre>
let myPromise = new Promise(function(myResolve, myReject) {
  // "Producing Code" (May take some time)
  myResolve(); // when successful
  myReject();  // when error
});

// "Consuming Code" (Must wait for a fulfilled Promise)
myPromise.then(
  function(value) { /* code if successful */ },
  function(error) { /* code if some error */ }
);
</pre>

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