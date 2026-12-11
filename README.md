# NeRV <img src="NeRV/NeRV3.ico" width="25" height="25" alt="">
[Windows] Utility to check if System .Net Core Runtimes are up-to-date (C#, .NET, xUnit) 

Running NeRV will tell you if you have the latest .Net runtimes installed and which versions they are. 

NeRV performs this by querying github for the latest Release of .Net Core and comparing that version number to the environment that this program runs in. In releases there are versions that query different editions of .Net Core.

![og-image](NeRV8.png)
![og-image](NeRV10.png)
## Notice
- If you are using this program on Windows Server to see if there is a new version to manually update, see this video:<br/>
<t/><a href="https://www.youtube.com/watch?v=UcACNMGSByc">
    Youtube - Justin Bentley BSE - Setup Automatic Updates for .Net Core Runtimes on Windows Server
</a><br/><br/>

- I had two options regarding the case that the specific version of .Net Core was not installed. Change the publish type to WinExe and extern Kernel32 (as I need a way to provide dialog before execution) which would provide a dialog if the version was not installed though this would start to degrade the option to be cross-platform. Therefore, if this application is run on a system that the specific .Net Core runtime is not installed on it will crash and you will recieve this Event (on a Windows machine).<br/><img src="WinServerEventViewerNetCoreVerNotInstalled.png" alt="Missing .NET runtime error"><br/>

- You can find the .Net Core Runtimes here: <a href="https://dotnet.microsoft.com/en-us/download/dotnet">https://dotnet.microsoft.com/en-us/download/dotnet</a> (if your hosting sites you want the Hosting Bundle).



## Testing with xUnit.
![og-image](test-shot.png)

