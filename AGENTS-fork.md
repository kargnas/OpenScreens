# AGENTS-fork.md

kargnas/OpenScreens is a fork of [burakgon/OpenScreens](https://github.com/burakgon/OpenScreens).
This file lists what the fork carries on top of upstream, so that every
upstream sync can check that each change survived, or drop it once upstream
has its own.

## Sync rules

- Take an upstream release by merging its tag (`git merge vX.Y.Z`), never by
  copying upstream's files over the fork's.
- Open pull requests on the fork: `gh pr create --repo kargnas/OpenScreens`.
  Nothing goes to upstream unless the user asks for it.
- Merge a sync pull request with a merge commit. Rebasing or squashing it
  drops upstream's history from the fork, and the next sync conflicts on
  every file.
- Upstream's CI builds with Xcode 27.2. The fork is built and installed on
  Macs with Xcode 26, so after a sync run
  `swift build --package-path Packages/OpenScreensKit --build-tests` and
  `swift test --package-path Packages/OpenScreensKit --no-parallel` locally.
- Where both sides add code in the same place, keep both. The fork's code
  has met upstream's in `SessionEndToEndTests.makeSession`'s parameters,
  `VNCSession`'s reconnect resets and Standard drawing path,
  `ConnectionSettings` after `minimumDesktopSize`, and `AppModel` after
  `open(_:configure:)`.

## Current patches

| Patch | Where | Why | Drop when |
|---|---|---|---|
| Thousands of Colours only where it can be drawn (15ff22d) | `ConnectionSettings.usesColorDepth(on:)`, `RemoteSession.configuration(for:)`, the Colours picker in `ConnectionSettingsForm` | A Mac in Standard sends its adaptive picture, which the engine draws in 32-bit only ("Apple DCT requires a 32-bit framebuffer"); asked for Thousands, the session stayed black | Upstream draws Apple DCT at 16-bit, or keeps Thousands out of a Mac's Standard itself |
| Full Quality when Standard's pictures cannot be drawn (cff95cf, `engine:`) | `FramebufferRenderBatchResult.failedRects`, `FramebufferPictures.swift`, `VNCSession.undrawablePicturesReason` and `picturesCannotBeDrawn` | A session whose pictures arrive and fail to decode looks connected and stays black | Upstream notices undrawable pictures and changes mode |
| The Mode menu names the mode in use (535cb48) | `RemoteSession.fallbackReason`, `QualityMenuItems`, `RFBTestServer.Configuration.sendsUndrawableTight` | Follows from the patch above | Together with it |
| Check Connection (36e47eb, 2e6c06f) | `ConnectionCheck.swift`, `ConnectionCheckView.swift`, `AppModel.trialSession`, `ConnectionSettings.fitOptionsToQuality(on:)`, the menu item in `LibrarySidebar`, the sheet in `LibraryView` | Tries each mode and says which shows the screen; VNC only, and it stops at a Mac's session question rather than answer it | Upstream has its own check |
| Live tests of Check Connection (29b3170) | `ConnectionCheckLiveTests.swift`, the read-me's paragraph on them | Runs the check against a real Mac from the package tests | Together with Check Connection |
| Buffer types in Remote Desktop's pixel conversion (a4486e0) | `RDPSessionDriver.convert(_:to:)` | Swift 6.3 in Xcode 26 cannot pick between `Data`'s raw and typed `withUnsafeBytes` there, so the package does not build | The fork is built with Xcode 27, or upstream names the types |

## Removed patches

- ~~Send a mouse wheel to a Mac as the wheel event it is (b80aa9c)~~: upstream
  took it as burakgon/OpenScreens#12 (be4d967) with more in it, and the
  v1.6.6 sync uses upstream's version.

## Sync history

| Date | Upstream | Merge commit | Notes |
|---|---|---|---|
| 2026-12-16 | v1.6.6 | 91e1f27 | From merge base 0be57b6 (between 1.3.0 and 1.5.0), 171 upstream commits. Seven files conflicted. The wheel patch went to upstream's version; the Remote Desktop build fix and the Check Connection fix were added. |
