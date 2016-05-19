`Welcome to the python-behave-selenium wiki!
(1).Selenium IDE 支持并且只支持Firefox 浏览器，支持的浏览器太少，而依附于Firefox 也不便于日后开展自动化
测试，但是，它的录制快捷好用！并且有代码转换功能，可以把Selenium 语言测试案例转为C#,Java 等语言的测试案
例，我建议使用Selenium IDE + FireBug 进行测试案例的编写，然后转为其他语言的测试案例后，再调用Selenium RC
运行测试案例。
(2).Selenium Core，它的优点是编写测试案例简单，并且支持绝大多数的浏览器，但缺点也同样明显，Selenium Core
需要远程安装，Selenese 语言也限制了复杂案例的可能性，并且没有良好的外部扩展，这是些都会是致命的问题。因为
一个款测试工具不可能100%满足你测试需求的，当它不能满足你测试需求时候，它必须有一个扩展机制可以让你可
以使用其他的方式满足你需求，否则这款测试软件即使功能强大，也请三思慎用，否则当投入大量资源后才发现某些
问题不能解决，那时候已经晚了，这是我的切身体会。
(3).Selenium RC 是我推荐使用的工具，它支持很多浏览器，可以使用C#，Java 等语言编写测试案例，易于维护，
同时提供了很好的扩展性，所以后续的文档我会以Selenium RC 作为默认的测试工具。

xpath的语法(转载自：http://www.cnblogs.com/jianjialin/archive/2009/02/01/1382056.html)

SeleniumAPI说明文档(转载自：http://wiki.javascud.org/display/springs/SeleniumRefrence)
Selenium IDE 下载：http://seleniumhq.org/download/
Firebug 下载：https://addons.mozilla.org/firefox/addon/1843

Selenium私房菜系列6 -- 深入了解Selenium RC工作原理(1)
http://www.cnblogs.com/hyddd/archive/2009/05/30/1492213.html
http://www.cnblogs.com/hyddd/archive/2009/05/30/1492289.html

Selenium私房菜系列8 -- 玩转Selenium Server
http://www.cnblogs.com/hyddd/archive/2009/05/30/1492492.html