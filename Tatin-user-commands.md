## Overview

For your daily work use the Tatin User commands.

Those commands share the prefix `tatin`, therefore this:

```
      ]tatin -?
```

provides a list with all user commands available.

For more details regarding a particular command, say `Pack`, enter:

```
      ]tatin.pack -?
```

## Installation

1. Download the latest release of the Tatin client

2. Unzip it into the `MyUCMDs/` folder.

   The `MyUCMDs/` folder is created by the Dyalog APL installer. Where to find it depends on your operating system:

   * Under Windows it is `(2 ⎕nq # 'GetEnvironment' 'USERPROFILE'),'\Documents\MyUCMDs\'`
   * Otherwise it is `$home/MyUCMDs/`

Any newly started instance of Dyalog 18.0 or later now comes with the Tatin user commands.

As a side effect the Tatin API is now available via `⎕SE.Tatin`.

Note that putting user command related stuff into this folder means that all versions of Dyalog APL installed on your machine will "see" them; this can be considered an advantage or a disadvantage: Tatin requires version 18.0 or better, but the commands will be listed in 17.1 and earlier versions as well. At the time of writing Dyalog does not provide a mechanism to hide user commands in an inappropriate version of Dyalog.

## Examples

....