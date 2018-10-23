#### How to use
To take a screenshot, simply call the new extension method for the webdriver:<br/>
`driver.TakeScreenshot(IScreenshotStrategy strategy)` - returns an array of bytes.<br/><br/>
Strategies are how the screenshot will be processed.

To process the screenshot, decorators are used.<br/>
[Here](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/Decorators) you can see the existing default decorators.
<br/><br/>
For example, to take a screenshot of the entire page:<br/>
`var bytesArr = driver.TakeScreenshot(new VerticalCombineDecorator(new ScreenshotMaker()));`<br/>
<br/>
You can combine decorators as you like.
For example - to make a screenshot of the entire page with cutting the footer.<br/>Code example:<br/>
```
var scMaker = new ScreenshotMaker();
var cutFooterDecorator = new CutterDecorator(scMaker);
cutFooterDecorator.SetCuttingStrategy(new CutElementInHeightThenCombine(_driver.FindElement(By.Id("footer"))));
var vcd = new VerticalCombineDecorator(cutFooterDecorator);
var screenArrBytes = _driver.TakeScreenshot(vcd);

```
Key points:
* When using the VerticalCombine decorator, it should be the first in the line.
* The last strategy should always be ScreenshotMaker - this strategy creates a screenshot. The others only change it.
<br/><br/>
You can create your custom decorators or your core strategy for taking a screenshot.