为什么要安装？
我们选择的Web自动化测试方案是基于Selenium的BDD测试方法，选用了容易入门的python语言来实现自动化测试的脚本。在正式进入编写脚本之前，需要安装一些基本的工具，包括
•	python环境以及相关框架
•	浏览器和相关工具
•	python编辑器或IDE
软件获取
我提供了一个onebox链接：
behave==1.2.5
nose==1.3.7
parse==1.6.6
parse-type==0.3.4
requests==2.8.1
selenium==2.48.0
six==1.10.0
Appium-Python-Client==0.22
下面的步骤里提到的软件这里都有提供
安装python环境以及相关框架
我们选择的是python 3.x版本，此版本对中文支持较2.x版本更好。python安装完毕之后，还需要安装selenium的pyhton binding和BDD框架behave。安装流程如下：
1.	安装python 3.5
2.	通过pip安装selenium和behave
这里我提供了一个自动安装的脚本，可以完成自动安装pyhton和相关框架。从onebox链接下载python+behave+selenium目录到本地，进入这个目录，双击install.bat，等待安装完成（命令行窗口关闭）
这个脚本做了下面几件事情：
1.	安装python 3.5到路径D:\Python-3.5
2.	添加路径D:\Python-3.5到Path环境变量
3.	pip安装behave以及selenium等python package
安装Firefox以及Selenium IDE
推荐在调试时使用Firefox浏览器。Firefox相对其他浏览器来说：
•	速度快
•	不用安装Driver，其他浏览器都需要安装Selenium Driver
•	有selenium IDE支持，提高定位元素和编写脚本的效率
安装Firefox浏览器
在onebox链接里的browsers目录里可以找到Firefox的安装文件Firefox Setup 42.0.exe，下载安装即可。
安装Selenium IDE
启动Firefox浏览器（Selenium IDE是一个Firefox Plugin，只支持Firefox），打开Selenuim IDE安装链接：http://release.seleniumhq.org/selenium-ide/2.9.0/selenium-ide-2.9.0.xpi
最新的安装链接可以在这里找到：http://www.seleniumhq.org/download/
弹出对话框选择Allow即可，安装完成后重启浏览器。
Selenium IDE的使用可以参考：http://www.seleniumhq.org/docs/02_selenium_ide.jsp
安装Chrome Driver
如果放弃使用Firefox或者无法使用Firefox，建议使用Chrome。在Chrome上使用Selenium必须安装Google Chrome Driver。在onebox链接里的browsers目录里可以找到压缩包chromedriver_win32.zip，下载解压到本地文件夹（建议放在如D:\SeleniumDrivers\的独立文件夹）中，并添加该文件夹完整路径到Path环境变量。
最新版这里可以找到：http://www.seleniumhq.org/download/
安装PyCharm社区版及Gherkin插件
这里我们选择的是JetBrains出品的python IDE，世界上最强大的python IDE，没有之一。这里选择的是免费的社区版。我们还需要Gherkin语言的插件（Gherkin是编写BDD测试用例的语言） 。
安装PyCharm社区版
在onebox链接可以找到PyCharm的安装文件pycharm-community-5.0.exe，下载安装即可
安装Gherkin语言插件
1.	打开PyCharm，选择菜单File->Settings，打开设置街界面
2.	设置界面上选择Plugins，再点击Install JetBrains Plugin...按钮，如图： 