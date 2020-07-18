## Overview 
Every package has a configuration file: that's one of the things that actually make it a package. It defines all there needs to be defined in order to consume the package, and to publish its existence to the world.

This is an example:

```
{
  alias: "",
  api: "DotNetZip",
  date: "2020-05-16",
  description: "Zipping and unzipping with.NET Core on all major platforms",
  files: "",
  group: "aplteam",
  name: "DotNetZip",
  project_url: "https://github.com/aplteam/DotNetZip",
  source: "DotNetZip.aplc",
  tags: "zip-tools;windows;mac-os;linux",
  version: "0.5.4",
}
```
## Details

### alias

By default a package is established in the target space under its own name. However, for ease of use but also in order to avoid possible name clashes, an alias can be defined. If not empty the packaged must be addresses by the alias rather than its own name.

## api

Defines the API of the package. In the example the package consists of a single class named `DotNetZip`, therefore the class name is identical with the API.

### date

### description

### files

### group

### name

### project_url

### source

### tags

### version