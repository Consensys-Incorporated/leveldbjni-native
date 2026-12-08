# LevelDB Native

[![CI](https://github.com/Consensys/leveldbjni-native/actions/workflows/ci.yml/badge.svg)](https://github.com/Consensys/leveldbjni-native/actions/workflows/ci.yml)

Provides an automated build for [LevelDB JNI](https://github.com/fusesource/leveldbjni).

## Current Status

Building supported on:

* Linux (x86_64)
* Linux (aarch64)
* Mac (x86_64)
* Mac (aarch64)

Desired but unsupported:

* Windows (x86)
    * Automated build not yet figured out.
    * Likely need to update the Visual Studio project at minimum.

## Building

The definitive process for building is defined in the [CI workflow](.github/workflows/ci.yml).
Generally however building involves running the `./build-<platform>.sh` script for the current
platform followed by `./assemble.sh` to build and test the resulting jar.

The aarch64 builds use cross-compilation so can be run (but not tested) on x86 machines.

Building a multiplatform jar requires running the required `./build-<platform>.sh` script for each
platform, potentially on multiple systems, then combining the results in `build/artifacts` before
running `./assemble.sh`.

# Dependency

Published to Maven Central.

```groovy
repositories {
  mavenCentral()
}
dependencies {
  implementation "tech.pegasys:leveldb-native:<version>"
}
```

# Releasing

Push a tag in the form `x.y.z` (or `x.y.z-RC1` for a prerelease). The CI workflow builds the
native libraries, publishes the jar to Maven Central and creates a draft GitHub release.