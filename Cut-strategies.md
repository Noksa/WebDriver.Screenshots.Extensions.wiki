### Build in Cut strategies
***
`CutElementHeightOnEntireWidthThenCombine`</br>
* Cuts an element uses his height, across the entire width of the screenshot, which passed to the class constructor in the screenshot if the element is in the viewport.
* If the element is not at the top or not at the bottom, then the cut area will be deleted and the image will be glued together.

Example:
```
var elementToCut = _driver.FindElement(By.Id("footer"));
var cuttingStrategy = new CutElementHeightOnEntireWidthThenCombine(elementToCut);
var scMaker = new ScreenshotMaker();
var cutFooterDecorator = new CutterDecorator(scMaker);
cutFooterDecorator.SetCuttingStrategy(cuttingStrategy);
var vcd = new VerticalCombineDecorator(cutFooterDecorator);
var screenArrBytes = _driver.TakeScreenshot(vcd);

```