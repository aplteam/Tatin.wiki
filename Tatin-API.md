## Overview

The user command are a convinient way to execute Tatin commands during your dayly work, but in case you want to, say, automate a build process etc. you might want to call Tatin functions via its API.

The reason is that although it is possible to call user commands programmatically, it's not the best way to execute code in ⎕SE due to the significant overhead of the user command framework.

The public API is (after installation) available via `⎕SE.Tatin`. (Technically those are all references pointing into `⎕SE._Tatin`).

## Installation

1. The first step is to get the latest release of the Tatin client into the `MyUCMDs/` folder. That bit is identical to the steps mentioned under "Installation" under [Tatin user commands](Tatin-user-commands).

   Therefore, if you have not done this yet, carry out these steps.

2. The nextstep is to make sure that Titan is automatically loaded into `⎕SE` once an instance of Dyalog is started.

   For this it's best to use a mechanism that was introduced with Dyalog 16.0: At start-up time the interpreter checks whether there is a script file by the name `setup.dyalog` available in the `MyUCMDs/` folder. If that is the case, it checks whether there is a function  `Setup` defined in that script. If that is the case the function is executed, and a right argument (a text vector "init") is provided.

   The MyUCMDs/ folder is created by the Dyalog APL installer. Where to find it depends on your operating system:

   * Under Windows check it is `(2 ⎕nq # 'GetEnvironment' 'USERPROFILE'),'\Documents\MyUCMDs\'`
   * Otherwise it is `$HOME/MyUCMDs/`

You can use that mechanism for setting up your environment in any way you like. In our case we want to make sure that Tatin is loaded into `⎕SE`.

Note that the client release comes with a file `Setup.dyalog.RemoveMe`. If you don't have a file `Setup.dyalog` in the `MyUCMDs/` folder yet you can just rename it. If you already use the mechanism you will already have such a file. In that case copy the required code into your own `Setup.dyalog`.

Note that the script also defines three helper functions: copy them over as well.