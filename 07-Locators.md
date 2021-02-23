Protractor supports all the locators supported by selenium
<pre>
const { element } = require("protractor");

describe('Protractor Locator Demo', function() {
    it('should have a title', function() {
      browser.get('http://juliemr.github.io/protractor-demo/');
      expect(browser.getTitle()).toEqual('Super Calculator');
      element(by.model('first')).sendKeys('5');
      element(by.model('second')).sendKeys('3');
      element(by.id('gobutton')).click();
      element(by.css("h2[class='ng-binding'")).getText().then((result)=>{
           console.log(result);
      })
    });
  });
</pre>