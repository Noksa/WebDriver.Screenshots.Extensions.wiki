#### How to use
To take a screenshot, call the overload of extension method for the webdriver:<br/>
`driver.TakeScreenshot(IScreenshotStrategy strategy)`<br/><br/>
For modify the screenshot, the decorators are used.<br/>
[Here](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/Decorators) you can find the built in decorators.
<br/><br/>
You can combine decorators as you like.<br/>
Also, you can specify additional behavior before and after taking a screenshot, like a hide scrollbars, see [here](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/ScreenshotMaker).
***
Key points:
* When using the `VerticalCombineDecorator`, it should be the first in the line.
* The last strategy in the line should always be ScreenshotMaker - this strategy creates a screenshot. The others only change it.<br/><br/>
You can create your custom decorators or your core strategy for taking a screenshot, if built in strategies are not enough to you.
***
For example, to take a screenshot of the entire page:<br/>
`var bytesArr = driver.TakeScreenshot(new VerticalCombineDecorator(new ScreenshotMaker()));`<br/>
or take a screenshot of the entire page with cutting the footer:<br/>
```
var scMaker = new ScreenshotMaker();
var cutFooterDecorator = new CutterDecorator(scMaker);
cutFooterDecorator.SetCuttingStrategy(new CutElementHeightOnEntireWidthThenCombine(By.Id("footer")));
var vcd = new VerticalCombineDecorator(cutFooterDecorator);
var screenArrBytes = _driver.TakeScreenshot(vcd);
```