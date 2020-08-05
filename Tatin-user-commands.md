## Overview

For your daily work use the Tatin User commands.

Those commands share the prefix `tatin`, therefore this:

```
      ]tatin -?
```

provides a list with all Tatin user commands available.

For more details regarding a particular command, say `Pack`, enter:

```
      ]tatin.pack -?
```

## Installation and update

Notes:

* With version 19.0 the Tatin client will be part of a standard installation.
* Installing and updating the Tatin client will be the same for the time being.

1. Download the latest release of the Tatin client from https://github.com/aplteam/Tatin/releases

2. Unzip it into the `MyUCMDs/` folder.

   The `MyUCMDs/` folder is created by the Dyalog APL installer. Where to find it depends on your operating system:

   * Under Windows it is `(2 ⎕nq # 'GetEnvironment' 'USERPROFILE'),'\Documents\MyUCMDs\'`
   * Otherwise it is `$home/MyUCMDs/`

Any newly started instance of Dyalog 18.0 or later will now come with the Tatin user commands.

As a side effect of executing any of the Tatin user command the Tatin API will become available via `⎕SE.Tatin`.

Putting Tatin into this folder has the benefit that it will be available in all versions of Dyalog APL installed on your machine. It has the drawback that this is a user-specific folder.

Tatin requires version 18.0 Unicode or better, therefore the `]TATIN` user commands won't be listed in either earlier versions of Dyalog or in the Classic version.

