#### How to use
To take a screenshot, simply call the new extension method for the webdriver:<br/>
`driver.TakeScreenshot(IScreenshotStrategy strategy)`<br/><br/>
Strategies are how the screenshot will be processed.

To process the screenshot, decorators are used.<br/>
[Here](https://github.com/Noksa/WebDriver.Screenshots.Extensions/wiki/Decorators) you can see the existing default decorators.

Key points:
* When using the VerticalCombine decorator, it should be the first in the line.
* The last strategy should always be ScreenshotMaker - this strategy creates a screenshot. The others only change it.
<br/><br/>
You can create your custom decorators or your core strategy for taking a screenshot.