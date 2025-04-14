# Manual test list

There are plenty of cases, which can not be tested easily in automated UI tests. We need to check all cases on the specified platforms. Please comment below, what you can confirm that it is (still) working or broken with the current release candidate. Also please report all regressions you can find.

<!-- editorconfig-checker-disable -->
<!-- prettier-ignore-start -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

  - [iOS / iPadOS](#ios--ipados)
  - [Android](#android)
  - [Linux Desktop](#linux-desktop)
  - [Web version](#web-version)
  - [Any platform](#any-platform)
- [How to join the public beta](#how-to-join-the-public-beta)
  - [iOS and iPadOS](#ios-and-ipados)
  - [Android](#android-1)
    - [PlayStore](#playstore)
  - [Linux Desktop (including Linux Phones)](#linux-desktop-including-linux-phones)
  - [Web](#web)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- prettier-ignore-end -->
<!-- editorconfig-checker-enable -->

## iOS / iPadOS

1. - [ ] App receives push notifications when it is in background/terminated
2. - [ ] QR Code scanner can still scan links to start a new chat
3. - [ ] Recording and playing voice messages works
4. - [ ] Sending and downloading files/images works
5. - [ ] Sharing texts/files/images from other apps to FluffyChat works
6. - [ ] Login with single sign on works
7. - [ ] Test if the app lock works as intended and appears on opening/resuming the app

## Android

8. - [ ] App receives push notifications over Firebase Cloud Messaging when it is in background/terminated
9. - [ ] App receives push notifications over Unified Push when it is in background/terminated
10. - [ ] QR Code scanner can still scan links to start a new chat
11. - [ ] Recording and playing voice messages works
12. - [ ] Sending and downloading files/images works
13. - [ ] Sharing texts/files/images from other apps to FluffyChat works
14. - [ ] Login with single sign on works
15. - [ ] Test if the app lock works as intended and appears on opening/resuming the app

## Linux Desktop
16. - [ ] Notifications for rooms, which are not in foreground, are working
17. - [ ] Sending and downloading files works
18. - [ ] Drag&Drop to send a file into a chat still works

## Web version
19. - [ ] Notifications for rooms, which are not in foreground, are working
20. - [ ] Sending and downloading files works

## Any platform
21. - [ ] Emote settings globally and for rooms are functional

---

# How to join the public beta

## iOS and iPadOS

You can install the latest release candidate of FluffyChat by using TestFlight:

https://testflight.apple.com/join/fhMtOXc0

> Please note: Apple reviews all apps in public TestFlight manually. This can take several days so the new version might not be out yet at the time you see this post.

## Android

### PlayStore

You can join the public beta program in the PlayStore:

https://play.google.com/apps/testing/chat.fluffy.fluffychat

> Please note: Google reviews all apps in the PlayStore Beta track manually. This can take several days so the new version might not be out yet at the time you see this post.

## Linux Desktop (including Linux Phones)

You can just use the `candidate` channel of our Snap version:

https://snapcraft.io/install/fluffychat/ubuntu

Also the `edge` channel contains the latest builds from main if you like.

## Web

Just use https://fluffychat.im/nightly
