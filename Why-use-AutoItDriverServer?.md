Some of you might think why use AutoItDriverServer, when there's already several existing solutions to integrate AutoIt with Selenium WebDriver in tests, etc.

That is true, but few describe how you can deploy the test in Selenium Grid or SauceLabs. They are mostly localhost execution based examples. And to deploy it in Grid or even RemoteWebDriver with those solutions would be a bit of a pain using SSH, PSExec.exe, authentication, an XML-RPC/SOAP/web service server, or some other equivalent.

With AutoItDriverServer, it's simpler using the same WebDriver API to handle both AutoIt and Selenium in your language of choice. And simply run a server (or another server if including Selenium server JAR for Grid/RemoteWebDriver) on the target host machine (i.e. AutoItDriverServer) to be able to remotely handle AutoIt requests.

Currently AutoItDriverServer is not built for Selenium Grid support so only runs standalone mode, but in the future, perhaps with help from others, it could be Grid compatible for easier deployment in Grid for tests that involve both AutoIt and Selenium.

AutoItDriverServer is the product of an initial idea I had in an old blog post: https://autumnator.wordpress.com/2011/12/22/autoit-sikuli-and-other-tools-with-selenium-grid/

Alternative options for integrating Selenium with AutoIt (typically not Grid supported by default):

http://www.joecolantonio.com/2014/07/02/selenium-autoit-how-to-automate-non-browser-based-functionality/

http://www.toolsqa.com/selenium-webdriver/autoit-selenium-webdriver/