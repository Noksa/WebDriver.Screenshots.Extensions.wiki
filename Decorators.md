#### Built in Decorators
***
`VerticalCombineDecorator`<br/>
* Used to create a screenshot of the entire page, not just the visible area.
<br/>Example of classic use:<br/>
`var bytesArr = driver.TakeScreenshot(new VerticalCombineDecorator(new ScreenshotMaker()));`
* It has one tuning method `SetWaitAfterScrolling(TimeSpan timespan)` that is responsible for waiting after scrolling before taking a screenshot. 
This method is used if the elements are updated after scrolling or the information is slowly loading after scrolling.
<br/>Example of usage with tuning method: 
```
var scMaker = new ScreenshotMaker();
var vcd = new VerticalCombineDecorator(scMaker);
vcd.SetWaitAfterScrolling(TimeSpan.FromMilliseconds(700));
var screenArrBytes = _driver.TakeScreenshot(vcd);
```
***
`CutterDecorator`<br/>
* Used to cut something on the screenshot. Most often it is an element.
* It has an obligatory tuning method `SetCuttingStrategy(ICuttingStrategy strategy)`, which is responsible for setting the [cut strategy](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/Cut-strategies) that will be used to cutting the screenshot.<br/>
Examples can be found [here](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/Cut-strategies).

***
`OnlyElementDecorator`<br/>
* Used to take a screenshot of the specified element only.
* It has an obligatory tuning method `SetElement(IWebElement element)`, which is responsible for set the element, screenshot of which you want to do.

Example:<br/>
```
var ele = _driver.FindElement(By.Id("hrId"));
var screenMaker = new ScreenshotMaker();
var onlyEleDecorator = new OnlyElementDecorator(screenMaker);
onlyEleDecorator.SetElement(ele);
var arr = _driver.TakeScreenshot(onlyEleDecorator);
```
