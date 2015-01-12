# Desired Capabilities

These are capabilities that AutoItDriverServer supports.

**Standard WebDriver Desired Capabilities**

* **takesScreenshot** = false (as in AutoItDriverServer does not support taking screenshots)
* n/a for the rest for now

**Custom Desired Capabilities specific to AutoItDriverServer**

For details on the specific functionalities of these capabilities, see the AutoItX documentation/help file in your AutoIt installation folder OR view the online AutoIt documentation, for [[AutoItSetOption|https://www.autoitscript.com/autoit3/docs/functions/AutoItSetOption.htm]]. Don't feel like repeating the info here. 

The default values for these capabilities if not specified in a WebDriver session follow that of the AutoIt defaults on startup (if not overridden) and thereafter the last set value from any previous session that overrode any values.

**NOTE:** that these capabilities may not all be currently utilized in the current version of AutoItDriverServer in terms of mapping to WebDriver commands available. However, they may be in the future.

* caretCoordMode
* expandEnvStrings
* mouseClickDelay
* mouseClickDownDelay
* mouseClickDragDelay
* mouseCoordinateMode
* sendAttachMode
* sendCapslockMode
* sendKeyDelay
* sendKeyDownDelay
* winDetectHiddenText
* winSearchChildren
* winTextMatchMode
* winTitleMatchMode
* winWaitDelay

# Element Location Strategy

AutoIt finds and manipulates elements/objects by several different location strategies as defined in the [[AutoIt controls documentation|https://www.autoitscript.com/autoit3/docs/intro/controls.htm]], see the online documentation or AutoItX help file documentation. As such, the translation/mapping to WebDriver element lookup becomes:

* **WebDriver Find by Method** = **AutoIt location strategy**
* Find Element By ID = [ID:value]
* Find Element By Name = [NAME:value]
* Find Element By XPath = [REGEXPCLASS:value]
* Find Element By CSS Selector = value passed "as is" unmodified to AutoIt
* Find Element By Tag Name = [CLASS:value]
* Find Element By Class Name = [CLASSNN:value]
* Find Element By Link Text = [TEXT:value]
* Any other unmentioned find by strategy = value passed "as is" unmodified to AutoIt

For value passed "as is" unmodified to AutoIt, that means you can define the locator as a freeform expression/value and thus can use multiple or targeted location strategy match that is available to AutoIt but not to WebDriver. See [[AutoIt controls documentation|https://www.autoitscript.com/autoit3/docs/intro/controls.htm]] for examples of the multiple location strategy or alternatively "targeted" location strategy.

**Finding single vs multiple elements**

AutoIt doesn't find or handle multiple elements specified by location strategy, therefore, finding elements in WebDriver is not implemented for AutoItDriverServer. You can only find singular elements.

# Supported/available WebDriver API/commands

Only the commands shown here are supported. Invoking any other command will return exception. These commands interface to the AutoItX COM/DLL methods.

General methods

* **Execute Script** - gives you shell execute access and returns the standard output from the execution. Beware that this may block WebDriver execution until the script completes.
* **driver.get()** - Instead of passing in a URL, pass in path to an application executable, etc. The command will then launch the specified application.
* **driver.findElement()** - and finding multiple elements not supported

WebElement methods

* **WebElement.click()**
* **WebElement.getText()**
* **WebElement.clear()**
* **WebElement.sendKeys()** - only supports plain text for now, doesn't handle modifier keys
* **Generic send keys not for element* - only supports plain text for now, doesn't handle modifier keys
* **WebElement.location** - returns x,y coordinates of element on desktop screen
* **WebElement.size** - returns width & height of element
* **WebElement.isDisplayed()** - returns indicator whether element is displayed or visible on screen or not
* **WebElement.isEnabled()** - returns indicator whether element is enabled or not
* **WebElement.isSelected()** - returns indicator whether element is selected or checked or not. Might not work against all elements, but not sure.
* **WebElement.getAttribute()** - get AutoIt supported control attribute values, see [[AutoIt ControlCommand|https://www.autoitscript.com/autoit3/docs/functions/ControlCommand.htm]] list of commands (i.e. control attributes). Currently only works for commands that don't require option arguments.
* **WebElement.getCssProperty()** - get AutoIt supported control property values, see [[AutoIt ControlCommand|https://www.autoitscript.com/autoit3/docs/functions/ControlCommand.htm]] list of commands (i.e. control properties). Currently only works for commands that don't require option arguments.
* **WebElement.findElement()** - and finding multiple elements not supported

Window control methods

* **driver.getTitle()** - of current active window
* **driver.close()** - close current active window
* **driver.switchTo().window(windowNameOrHandleValue)** - switch to a window using window name or window handle value
* **driver.manage().window().setSize(new Dimension(width, height))** - resize current active window or specified window by name or handle value
* **driver.manage().window().getSize()** - get window size/dimensions for current active window or specified window by name or handle value
* **driver.manage().window().setPosition(new Point(x,y))** - move current active window or specified window by name or handle value
* **driver.manage().window().getPosition()** - get window location or coordinates (relative to top left corner 0,0 of screen) for current active window or specified window by name or handle value
* **driver.manage().window().maximize()** - maximize window for current active window or specified window by name or handle value
* **driver.getWindowHandle()**
* **driver.getWindowHandles()** - from the JSONWireProtocol, AutoItDriverServer only implements get current window handle, not get all window handles. Though if needed to avoid bugs/issues, we could perhaps have an implementation for get all window handles that simply returns a list of 1 - the current window handle

Mouse operations supported via JSONWireProtocol methods and Actions API:

* drag & drop
* mouse up
* mouse down
* mouse move to element
* mouse move to element with offset
* mouse move to offset (relative to mouse location)
* right mouse click
* mouse click
* mouse double click

# Limitations in & notes on WebDriver API implementation

* no find elements
* no get window handles
* no timeouts mapping
* no proper WebDriver exceptions for elements since the mapping from desktop GUI object that's kind of more stateless for AutoIt to WebDriver is kind of tricky, you'll just get generic exceptions on failure most of the time.

As AutoIt recognizable desktop GUI objects are not quite like DOM objects, and the nature of how those work and desktop application testing differs from web testing, there is no real object reference to a WebElement on locating it. So the server tracks the located element for future manipulation by encoding it's initial location strategy value that was used to find it, and returning this back to the client for future requests to manipulate the same element. The encoding is done with base 64 then URL encoding the result. This result becomes the WebElement reference ID/value. It gets decoded by the server when it receives the request to then use to lookup the element again.