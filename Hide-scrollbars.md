#### How to hide scrollbars at the screenshot
This is possible only when using built it core stategy ScreenshotMaker.<br/>
Just call method `RemoveScrollBarsWhileShooting()` before `TakeScreenshot` are called.
* While taking a screenshot, the scrollbars will be hidden.
* After taking the screenshot, the scrollbars will be visible again.

Code example:
```
var scmkr = new ScreenshotMaker();
scmkr.RemoveScrollBarsWhileShooting();
var arr = Driver.TakeScreenshot(scmkr);
```
Images example:
* [Before screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/RemoveScrollBarsWhileShooting/ScrollsBeforeScreen.PNG)
* [While taking screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/RemoveScrollBarsWhileShooting/ScrollsAfterScreen.png)
* [After screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/RemoveScrollBarsWhileShooting/ScrollsBeforeScreen.PNG)
***