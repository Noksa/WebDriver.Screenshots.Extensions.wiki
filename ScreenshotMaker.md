#### ScreenshotMaker
This is the default core strategy that directly take a screenshot.

This class has additional settings, through which it is possible to set additional behavior before or after taking a screenshot:
***
 Method `SetElementsToHide(IEnumerable<By> Bys)`<br>
* Sets which elements will be hidden from the DOM before taking the screenshot.
* Elements will be hidden if they are in the viewport.
* After taking the screenshot, the hidden elements will become visible again.
* Bys - collection, how to find the elements that need to be hidden from the DOM until screenshot was taken.
* Be careful, if any of the Bys finds more than one element, they all will be hidden.

Code example:
```
var screenMaker = new ScreenshotMaker();
var by = By.Id("hrId");
screenMaker.SetElementsToHide(new[] { by });
var arr = Driver.TakeScreenshot(screenMaker);
```

Images example:
* [Before screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/SetElementsToHide/before.PNG)
* [While taking screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/SetElementsToHide/screentaking.png)
* [After screenshot](https://github.com/Noksa/WebDriver.Screenshots.Extensions/blob/master/WDSETests/Examples/SetElementsToHide/after.PNG)
***
Method `RemoveScrollBarsWhileShooting()`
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