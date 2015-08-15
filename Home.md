WinAppDriver is a GUI test automation library for use with Windows applications, and technically it is a [[WebDriver implementation|Protocol-Implementation]] for Windows applications.

In the beginning, it supports only [[store apps|Store-Apps]], and then the support for [[traditional desktop application|Desktop-Applications]] is added. As the name suggests, it aims for being a single tool for test automation of all kinds of Windows applications, therefore the support for [[CEF-based desktop applications|CEF-Based-Applications]] and [[Windows Phone apps|Phone-Apps]] are planned as well.

Give it a try! To get started, follow the instructions described in [[Getting Started|Getting-Started]], install WinAppDriver, and your [feedback](https://github.com/imsardine/winappdriver/issues) is highly appreciated.

Hope that this tool will make our life more easier if you are asked to implement automated test against Windows applications.

## Background

As a test developer, and because of multi-platform release strategy, chances are that you have to implement automated tests against Windows applications, in addition to Android, iOS, web and even OS X applications.

Inspired by the design of [Appium](https://github.com/appium/appium), what we want to do is encapsulate verbosity, security considerations and tricks, and expose a well-known WebDriver API to test developers. Because there is no existing open-source tools like this, we [started the development of WinAppDriver](https://github.com/imsardine/winappdriver/commit/62341aff65c6c4a59e899bbe04687c44faaf5278) in Dec, 2014.

The diagram below shows its components and how they interact.

[[images/architecture2.png]]

([[more...|Background]])

## Philosophy

 * As a testing tool, it is important to have as few dependencies as possible.
 * Application under test (AUT) and test code do not have to run on the same machine.
 * Test developers have freedom of choice in their programming languages and testing frameworks.
 * Inject native input events to simulate user interactions whenever it is possible.
 * Follow de facto standards and be compatible with [Selenium](http://www.seleniumhq.org/download/#client-drivers) and [Appium](http://appium.io/slate/en/master/#appium-client-libraries) client libraries (or language bindings).
