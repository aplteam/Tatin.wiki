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

In real life things get messy pretty quickly: imagine that the function produces a wrong result instead of crashing. Fixing that might well cause a consumer of the package a headache because she might have coded in a way that actually relied on the bug.

That's a problem Semantic Versioning cannot help you with. It all dependes on the details...