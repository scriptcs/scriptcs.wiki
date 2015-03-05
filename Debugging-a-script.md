scriptcs Debugging overview
===========================
This document explains by example the steps required to use Visual Studio to debug .csx files that are executed with scriptcs. Hopefully you won't need to debug very often, but if you are in need be sure to follow this example.

Prerequisites
--------------
1. The following example shows how you can debug the [WebApiHost sample](https://github.com/scriptcs/scriptcs-samples/tree/master/webapihost). This procedure assumes that you have the .csx, `scriptcs_packages.config` and `scriptcs_packages` folder already setup.
2. You must have Visual Studio 2012, the [Visual Studio 2012 SDK](http://www.microsoft.com/en-us/download/details.aspx?id=30668), and [Roslyn CTP](http://msdn.microsoft.com/en-us/vstudio/roslyn.aspx) installed.

Steps
-----

1. Open Visual Studio.
1. Open the **Open Project** dialog by navigating to File -> Open -> Project/Solution.
1. Locate the folder where the scriptcs.exe file is located and open the executable file. Yes, you can open an .exe in VS!
1. Right-click the scriptcs solution item and click **Properties**.
1. Provide values for the following fields:
	* Arguments: `server.csx -debug`
	* Working directory: the source folder of the app you want to debug, in this the directory where server.csx is located.
1. Close the **Properties** window and save the solution.
1. Add server.csx to the solution by right-clicking the solution and selecting **Add Existing Item**.
1. Set a breakpoint in the `return "Hello World";` line of the **TestController**.
1. Press F5.
1. Open any browser and navigate to localhost:8080/api/test.

That's it, the breakpoint will be hit. You have all the goodness of VS, such as the Immediate Window, Add Watch to help you debugging.