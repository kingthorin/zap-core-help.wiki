# Selenium #

The Selenium add-on provides WebDrivers, for other add-ons, to invoke and remotely control web browsers. It's also bundled the HtmlUnit web browser, an headless Java based web browser.

The add-on also adds a right click option to ZAP panels that list URLs (such at the History and Sites tree) which allows you to open the selected URL in any of the supported browsers.

## Supported Browsers ##

The following web browsers are supported:

<table> 
 <tbody>
  <tr> 
   <th>Name</th> 
   <th>ID</th> 
   <th>Requirements/Notes</th> 
  </tr> 
  <tr> 
   <td>Chrome</td> 
   <td>chrome</td> 
   <td>The following versions are known to work: 59 and 60 (older versions might work too). Requires ChromeDriver, if not on the system's PATH, it can be set in the options. For more information on ChromeDriver and how to obtain it refer to the <a href="https://sites.google.com/a/chromium.org/chromedriver/" rel="nofollow">ChromeDriver website</a>. </td> 
  </tr> 
  <tr> 
   <td>Firefox</td> 
   <td>firefox</td> 
   <td>The following versions are known to work: 45 (ESR), 46, 47.0.1, 54, and 55 (older versions might work too). Some versions are known to not work, for example, 47.0. Newer versions (≥ 48) require geckodriver, it can be set in the options. For more information on geckodriver and how to obtain it refer to the <a href="https://github.com/mozilla/geckodriver" rel="nofollow">geckodriver website</a> (see footer note for caveat when using geckodriver). </td> 
  </tr> 
  <tr> 
   <td>HtmlUnit</td> 
   <td>htmlunit</td> 
   <td>Bundled browser, does not have any requirement.</td> 
  </tr> 
  <tr> 
   <td>Internet Explorer</td> 
   <td>ie</td> 
   <td>The following version is known to work: 11 (older versions might work too). Requires IEDriverServer, if not on the system's PATH, it can be set in the options. For more information on IEDriverServer refer to the <a href="https://code.google.com/p/selenium/wiki/InternetExplorerDriver" rel="nofollow">IEDriverServer website</a> (see footer note for caveat when using Internet Explorer). </td> 
  </tr> 
  <tr> 
   <td>Opera</td> 
   <td>opera</td> 
   <td>Temporarily not working.</td> 
  </tr> 
  <tr> 
   <td>PhantomJS</td> 
   <td>phantomjs</td> 
   <td>The following version is known to work: 2.1.1 (older versions might work too). Requires PhantomJS binary, if not on the system's PATH, it can be set in the options. For more information on PhantomJS and how to obtain it refer to the <a href="http://phantomjs.org/" rel="nofollow">PhantomJS website</a> (see footer note for caveat when using PhantomJS). </td> 
  </tr> 
  <tr> 
   <td>Safari</td> 
   <td>safari</td> 
   <td>&nbsp;</td> 
  </tr> 
 </tbody>
</table>

To use Firefox, Chrome, Internet Explorer, Opera, PhantomJS and Safari, you must have them installed in your system. The ID of the browser can be used to choose the browser when configuring ZAP through the command line or using the ZAP API (for example, to set the AJAX Spider to use one or other browser).

Some of the requirements (e.g. WebDrivers) of the browsers can be configured in the [Options Selenium screen][].

## Bundled WebDrivers ##

ZAP provides add-ons with the WebDrivers, when those add-ons are installed ZAP will attempt to use those bundled WebDrivers by default. Some OSs might not have a WebDriver for some of the browsers, in those cases ZAP will inform, in the options panel, that there's no bundled WebDriver available. The bundled WebDrivers can also be (re)set with the 'Bundled' button (for example, if another WebDriver was manually set). Not all browser versions are supported with the bundled WebDrivers, it's recommended that newer/latest versions of the browsers be used whenever possible.

**Note:** ZAP add-ons can add additional browsers.

**Firefox/geckodriver Note:** There's an issue ([Bug 1103196][]) that prevents HTTPS sites from being used in versions ≥ 48 and < 52.

**PhantomJS Note:** There's an issue ([Issue \#11342][Issue _11342]) that prevents sites at localhost, 127.0.0.1 and ::1 from being proxied through ZAP. Until a fix is available is advised to not use it in those cases. Some add-ons might choose to show warning message when that happens. As workaround one could define, in the `hosts` file, a domain name mapping to the local address and use that domain name instead.

**Internet Explorer Note:** Not all versions of Internet Explorer work out of the box, refer to the [IEDriverServer website][] for more details on how to configure them.

## See also ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpAddonsSeleniumOptions" rel="nofollow">Options Selenium screen</a></td> 
   <td>for an overview of the Selenium Options</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpAddonsSeleniumApi" rel="nofollow">API</a></td> 
   <td>for an overview of the Selenium API</td> 
  </tr> 
 </tbody>
</table>


[Options Selenium screen]: HelpAddonsSeleniumOptions
[Bug 1103196]: https://bugzilla.mozilla.org/show_bug.cgi?id=1103196
[Issue _11342]: https://github.com/ariya/phantomjs/issues/11342
[IEDriverServer website]: https://code.google.com/p/selenium/wiki/InternetExplorerDriver#Required_Configuration