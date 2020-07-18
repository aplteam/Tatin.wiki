## Format

A version number following the rules for Semantic Versioning always has the format `{major}.{minor}.{patch}`. After `{patch}` there might be more information available, but this is just for convinience; Tatin would simply ignore any additional pieces of information.

Valid examples for a version number are therefore:

```
0.1.0
1.0.0
12.23.199
1.2.3-beta-1
```

The Semantic Versioning rules lay out when exactly which part of the version number may or must be bumped.

## The rules

### The Patch Number

The patch number is bumped **only** _when a change does not affect compatability_. 

A typical example is a bug fix: imagine that a particular piece of data crahses a function in the package. When you fix that problem then you may bump the patch number because nothing else has changed. A consumer of the package can be sure that everything that worked before will still work.

In real life things get messy pretty quickly: imagine that the function produces a wrong result instead of crashing. Fixing could cause a consumer of the package a headache in case she coded in a way that makes her application now _relying_ on the bug.

If the bug is of the kind consumers are likely to rely on then you should actually bump the Major number than the Patch number - see there.

### The Minor Number

In case you just add functionality to a package bump the minor number. 

That means that compatability should still be guaranteed: anything else works exactly as before. A consumer should be confident when updating the package that nothing will break. She just may take advantage of, say, a function  added to th API.

### The Major Number

When you change the API not by just adding stuff but by deleting stuff, or changing the parameters that an API function requires, then the package is incompatible with earlier versions. That requires you to bump the Major number.

Note that from a general point of view these two packages:

```
aplteam-foo-1.0.0
aplteam-GOO-1.0.0
```

have as much in common as

```
aplteam-foo-1.0.0
aplteam-foo-2.0.0
```

In other words: they are different packages.


## Why Semantic versioning

Before the introduction of the rules of Semantic Versioning everybody assigned version numbers to their liking. Updating to a new version always carried a significant risk that things would break.

With the rules of Semantic Versioning in place if everybody involved acts accordingly and sensibly, updating should be safe. Of course people make mistakes, so there is still a chance that a new version will breakd things anyway, but the chances are now much better then before the introduction of Semantic Versioning.