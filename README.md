# Husk releases

Public distribution point for Husk, a macOS menu bar app that removes tracking parameters from the links you copy.

This repository holds only the Sparkle appcast and the signed, notarized release files. The source code lives in a separate repository.

Each update archive is signed with an EdDSA key. Husk checks that signature before it installs anything, so it rejects a changed download, wherever it came from.

## Appcast

https://raw.githubusercontent.com/purabytes-hq/husk-releases/main/appcast.xml
