### Build in Cut strategies
***
`CutElementHeightOnEntireWidthThenCombine`</br>
* Cuts an element across the entire width of the screenshot (even if element's width not equal screen width), which passed to the class constructor, by using his coordinates and height, if the element is in the viewport.
* If the element is not at the top or not at the bottom, then the cut area will be deleted and the image will be glued together.

Example:
```
var by = By.Id("footer");
var cuttingStrategy = new CutElementHeightOnEntireWidthThenCombine(by);
var scMaker = new ScreenshotMaker();
var cutFooterDecorator = new CutterDecorator(scMaker);
cutFooterDecorator.SetCuttingStrategy(cuttingStrategy);
var screenArrBytes = _driver.TakeScreenshot(cutFooterDecorator);

```