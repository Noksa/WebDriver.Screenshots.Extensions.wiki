#### How to hide elements at the screenshot
This is possible only when using built it core stategy ScreenshotMaker.<br/>
Just call method `SetElementsToHide(IEnumerable<By> Bys)` before `TakeScreenshot` are called.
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