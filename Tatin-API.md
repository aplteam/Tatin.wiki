## Overview

The user commands are a convinient way to execute Tatin commands during your daily work, but in case you want to, say, automate a build process etc. you might want to call Tatin functions via its API.

The reason is that although it is possible to call user commands programmatically, it's not the best way to execute code in ⎕SE due to the significant overhead caused by the user command framework.

The public API is (after installation) available via `⎕SE.Tatin`. Technically everything in `⎕SE.Tatin` is just a reference pointing into `⎕SE._Tatin`.

## Installation

1. Follow the installation instructions given on the [Tatin user commands](Tatin-user-commands) page.

2. The nextstep is to make sure that Titan is automatically loaded into `⎕SE` once an instance of Dyalog is started.

   While the user command framework allows code to be copied into `⎕SE` when a user command is called for the first time after firing up an instance of Dyalog, there is no such mechanism for the Tatin API, therefore we need to take action in order to make them available asap.

For this it's best to use a mechanism that was introduced with Dyalog 16.0: At start-up time the interpreter checks whether there is a script file by the name `setup.dyalog` available in the `MyUCMDs/` folder. If that is the case, it checks whether there is a function  `Setup` defined in that script. If that is the case the function is executed, and a right argument (a text vector "init") is provided.

The MyUCMDs/ folder is created by the Dyalog APL installer. Where to find it depends on your operating system:

* Under Windows check it is `(2 ⎕nq # 'GetEnvironment' 'USERPROFILE'),'\Documents\MyUCMDs\'`

* Otherwise it is `$HOME/MyUCMDs/`

You can use that mechanism for setting up your environment in any way you like. In our case we want to make sure that Tatin is loaded into `⎕SE`.

Note that the client release comes with a file `Setup.dyalog.RemoveMe`. If you don't have a file `Setup.dyalog` in the `MyUCMDs/` folder yet you can just move this file into the `MyUCMDs/` folder and rename it. If you already use the mechanism you will already have such a file. In that case copy the required code into your own `Setup.dyalog`.

Note that the script also defines three helper functions: copy them over as well.