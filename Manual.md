
**This is WIP!**

<!-- editorconfig-checker-disable -->
<!-- prettier-ignore-start -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Basics](#basics)
  - [Before being logged in](#before-being-logged-in)
    - [How do I log in with username and password?](#how-do-i-log-in-with-username-and-password)
    - [How do I log in with SSO (For example Mozilla or Element One)?](#how-do-i-log-in-with-sso-for-example-mozilla-or-element-one)
  - [In the Room list](#in-the-room-list)
    - [How do I start a new room?](#how-do-i-start-a-new-room)
    - [How do I start a new direct message?](#how-do-i-start-a-new-direct-message)
    - [How do I join an existing room?](#how-do-i-join-an-existing-room)
    - [How do I join an existing room on another server?](#how-do-i-join-an-existing-room-on-another-server)
  - [In a Room or Direct Message](#in-a-room-or-direct-message)
    - [How do I change the title of a room I manage?](#how-do-i-change-the-title-of-a-room-i-manage)
    - [How do I change the topic of a room I manage?](#how-do-i-change-the-topic-of-a-room-i-manage)
    - [How do I change the permissions of a room I manage?](#how-do-i-change-the-permissions-of-a-room-i-manage)
  - [In the User Profile](#in-the-user-profile)
    - [How do I change my Display Name?](#how-do-i-change-my-display-name)
    - [How do I change my Avatar?](#how-do-i-change-my-avatar)
  - [In the Settings](#in-the-settings)
    - [How do I change the Look of my Client?](#how-do-i-change-the-look-of-my-client)
  - [Bug reporting basics](#bug-reporting-basics)
- [Intermediate](#intermediate)
  - [Emotes](#emotes)
    - [What are emotes?](#what-are-emotes)
    - [Are Emotes the same as Sticker?](#are-emotes-the-same-as-sticker)
    - [How do I use the Emotes setting?](#how-do-i-use-the-emotes-setting)
    - [How do I use Emotes in chats?](#how-do-i-use-emotes-in-chats)
    - [How do I use Emotes from others?](#how-do-i-use-emotes-from-others)
  - [Bug Reporting with logs](#bug-reporting-with-logs)
  - [FAQ - Frequently Asked Questions](#faq---frequently-asked-questions)
    - [I use tiling WM, how do I disable the title bar?](#i-use-tiling-wm-how-do-i-disable-the-title-bar)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- prettier-ignore-end -->
<!-- editorconfig-checker-enable -->

# Basics
## Before being logged in
### How do I log in with username and password?

To login using your username, you first have to open the Application.
You will get greeted by a server field, a button named “Log in” or the translation of that according to your system language.

<img height="300px" target="_blank" src="uploads/68ed3f7c33b7c290e457d37e249266e3/image.png">

(Click image to see in full)

Now you have 2 choices. Do you know your server address? Then go ahead and put it into the top field before you continue.
If you only have a username and password, continue clicking the button.

From there, please fill the 2 fields and click log in. The Server will get detected automatically, and you should start to see your rooms.

### How do I log in with SSO (For example Mozilla or Element One)?

SSO is the most straightforward way of logging into Fluffychat.

1. You put your server's address into the field at the top (For example: `https://mozilla.org` for Mozilla)
2. You should see the SSO login options show up. Click the one you use for login.
3. A browser should open. Use your login details and continue until redirected to Fluffychat
4. FluffyChat should now log in to your Matrix Account.

## In the Room list
### How do I start a new room?
### How do I start a new direct message?
### How do I join an existing room?
### How do I join an existing room on another server?
## In a Room or Direct Message
### How do I change the title of a room I manage?
### How do I change the topic of a room I manage?
### How do I change the permissions of a room I manage?
## In the User Profile
### How do I change my Display Name?
### How do I change my Avatar?
## In the Settings
### How do I change the Look of my Client?
## Bug reporting basics
If you report any kind of Bug, please first search for it at the [existing issues](https://github.com/krille-chan/fluffychat/issues).

If there is none, please start by creating an issue by filling out the issue template to your best effort.
That means, as a minimum, you need to include the Version and the System you are using also include a description of what went wrong.
If possible, please also include a screenshot!

# Intermediate
## Emotes
### What are emotes?
### Are Emotes the same as Sticker?
### How do I use the Emotes setting?
### How do I use Emotes in chats?
### How do I use Emotes from others?
## Bug Reporting with logs
_Please also read the bug reporting basics first!_

## FAQ - Frequently Asked Questions

### I use tiling WM, how do I disable the title bar?

It should get disabled when you specify environment variable `GTK_CSD=0`.

