## Overview

The user command are a convinient way to execute Tatin commands during your dayly work, but in case you want to, say, automate a build process etc. you might want to call Tatin functions via its API.

The reason is that although it is possible to call user commands programmatically, it's not the best way to execute code in ⎕SE due to the significant overhead of the user command framework.

The public API is (after installation) available via `⎕SE.Tatin`. (Technically those are all references pointing into `⎕SE._Tatin`).

## Installation

1. The first step is to get the lates release of the tatin client into the `MyUCMDs/` folder. See the [