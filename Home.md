# Getting Started

## Install Visual Studio 2015

[Install Visual Studio 2015 with Update
1](<https://msdn.microsoft.com/en-us/subscriptions/downloads/hh442898.aspx>).
Customize installation and select all features (should be 32 GB). 

## IDE Additions

### Task Runner Explorer 

### Grunt and Gulp are task 

## ASP.NET 5

All **ASP.NET 5** projects are considered **DNX**  projects, where **DNX**  is
an acronym which stands for **.NET Execution Environment**. So what is **DNX**,
you might ask? 

>   The .NET Execution Environment (DNX) is a software development kit (SDK) and
>   runtime environment that has everything you need to build and run .NET
>   applications for Windows, Mac and Linux. It provides a host process, CLR
>   hosting logic and managed entry point discovery. DNX was built for running
>   cross-platform ASP.NET Web applications, but it can run other types of .NET
>   applications, too, such as cross-platform console apps. 

More details can be found here:
<https://docs.asp.net/en/latest/dnx/overview.html> 

We cannot discuss **DNX** without at least mentioning **Kestrel**. 

>   Kestrel is a cross-platform web server based
>   on [libuv](<https://github.com/libuv/libuv>), a cross-platform asynchronous
>   I/O library. Kestrel is open-source, and you can [view the Kestrel source on
>   GitHub](<https://github.com/aspnet/KestrelHttpServer>). Kestrel is a great
>   option to at least include support for in your ASP.NET 5 projects so that
>   your project can be easily run by developers on any of the supported
>   platforms. You add support for Kestrel by including “Kestrel” in your
>   project’s dependencies listed in `project.json.` 

**DNU** & **DNVM** are both additional CLIs that work with **DNX**. 

-   DNU, .NET Utility
-   DNVM, .NET Version Manager 

### Commands 

For details on what we mean by commands and how they are used, please visit
here: <https://docs.asp.net/en/latest/dnx/commands.html> 

MVC 6 & Web API 2 (Unified)
---------------------------

If you’re familiar with previous versions of **ASP.NET** and **MVC**, well then
you share in my pain and frustration of dealing with the
[System.Web.Http](<https://msdn.microsoft.com/en-us/library/system.web.http(v=vs.118).aspx>)
for **Web API** and
[System.Web.Mvc](<https://msdn.microsoft.com/en-us/library/system.web.mvc(v=vs.118).aspx>)
for **MVC**. The problem was that there were far too many overlapping concepts
and this resulted in identical class implementations. However, we have 

>   **MVC**, **Web API** and **Web Pages** provide complementary functionality
>   and are frequently used together when developing a solution. However, in
>   past **ASP.NET** releases, these programming frameworks were implemented
>   separately and therefore contained some duplication and inconsistencies.
>   With **MVC 6**, we are merging those models into a single programming model.
>   Now, you can create a single web application that handles the Web UI and
>   data services without needing to reconcile differences in these programming
>   frameworks.

## Node.js

Unfortunately **Visual Studio 2015** installs with **Node.js**, and I say
“unfortuntately” because it is unfortunate that it installs with a dated
version. It installs with version 1.4.9, and **AngularJS 2** requires \~2.0.0 --
(as of 12/29/15 **Node.js** is at version 3.3.12).  While we will not be using
**Node.js** for hosting our web application(s), we will be using **Node.js** for
its package manager, namely **npm**. 

Download and install the latest version here: <https://nodejs.org/en/> 

Once installed, the path needs to be added to the External Web Tools and located
at the top as depicted below: 

![](C:\Users\cpined1\Desktop\Welcome\vs15-externaltools.png) 

Navigate to the following directory to change the *npm.cmd* file contents, open
with text editor (as Administrator). 

`C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\Microsoft\Web Tools\External\npm.cmd`

Replace the contents of the file with the following:

`@"C:\Program Files\nodejs\node.exe" "C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js" %*`

Now **Visual Studio 2015** will utilize the **npm** version that was installed
from the steps above. 

### npm 

With the install of **Node.js**, **npm** is also installed. This is another CLI
that allows for package management, primarily of *JavaScript* and *CSS* files.
**Npm** is to **Node.js** as **NuGet** is to **Visual Studio**. 

>   **Node.js'** package ecosystem, [npm](<<https://www.npmjs.com/>>), is the
>   largest ecosystem of open source libraries in the world! 

#### commands 

`npm start`

`npm run tsc`

### bower 

### gulp 

### tsd 

Combating Proxies
----------------- 

Being that in most work environments, we are sitting behind a proxy -- we need
to configure this correctly in order to function as desired. Most (if not all)
of these new command line interfaces need to have their proxies configured in
different ways. The table below is an initial stab at the collective locations
and relative commands and/or file content and name for each unique
configuration. 

| Executable (or file name) | Command |
|---------------------------|---------|
| .gitconfig                |         |

AngularJS 2.0
------------- 

**Angular 2.0** is currently in its BETA release, with expectations of
delivering a fully-featured initial version in early 2016.

TypeScript 1.7.6
----------------