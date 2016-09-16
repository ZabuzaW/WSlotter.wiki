# Getting started
Launch **FrameLauncher.java** or the **jar-file** of our _release candidates_.

![Example Usage]( http://i.imgur.com/QeyolGb.jpg)

The program will now try to assign to the given event by posting your text with your account on the given site.

In the above example it will first open a new window from the selected browser. Then it visits the given web site and tries to login. If this was successful it checks if posting is possible. If not, it will refresh and check again until it is possible or the __Stop-Button__ is pressed. As soon as posting is possible, it will post the given text and close the window.

# Settings
For some browser it is necessary to set a driver executable (because it is not supported by default). It may also be possible that you wish to use a different driver than the default.<br/>
In any case, you can set the driver executable to use for a given browser in the settings menu.<br/>
Inside our __\lib\driver\__ folder you can already find some driver for different browser.

From the settings menu it is also possible to select the browser binary to use. This is necessary if you have installed the browser in an other directory than the default.

![Settings Menu]( http://i.imgur.com/UwCJ9zQ.jpg)

# Troubleshooting
If the tool is unable to open an instance of the selected browser first make sure you have installed it. It may also be possible that the library (_Selenium_) does not support the browser by default. In this case you need to select a driver executable, refer to the section __Settings__.<br/>
If you have installed the browser in an other than the default directory, you need to set the path to the browser binary, refer to the section __Settings__.<br/>
Depending on the browser and its __version__, it may also be possible that unknown problems occur. You may try to find a solution by using keywords like _selenium_ and _browser version support_. For example, the current version of __Selenium__ has difficulties in supporting the newest versions (>v51) of _Firefox_.

If any other problem occurs, please contact us.