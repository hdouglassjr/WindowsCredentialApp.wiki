# Welcome to the WindowsCredentialApp wiki!
---
## Project Details
This repository is a working WPF UI application to list windows generic credentials stored in the Credential Manager  using the builtin command cmdkey:
```
>cmdkey /list:DemoTarget*
Currently stored credentials for DemoTarget*:

    Target: DemoTarget2
    Type: Generic
    User: DemoUser

    Target: DemoTarget4
    Type: Generic
    User: DemoUser4

    Target: DemoTarget3
    Type: Generic
    User: DemoUser3
```
In addition to just listing your generic credentials, it also gives you the ability to:
* Filter credentials
* Select credentials
* Update password of selected credentials
* Delete selected credentials
* Dialog messages for input issues

What inspired this idea was to alleviate constant manual updating of passwords through the Credential Manager applet or issuing commands via the command line using cmdkey.exe.  This UI can dynamically select, filter and update or delete generic windows credential from one to a bulk selection.  It makes use of the helpful Credential Management API posted by [ilyalozovyy][id] and UI styling and themes using [MahApps][id2] and [MaterialDesignXAML][id3].

## What it Enhances
[[https://github.com/hdouglassjr/WindowsCredentialApp/blob/master/WindowsCredWpfApp/images/Windows10CredMgr.png]]

## The User Interface
[[https://github.com/hdouglassjr/WindowsCredentialApp/blob/master/WindowsCredWpfApp/images/WinCredUI.png]]

## Filter Demo
[[https://github.com/hdouglassjr/WindowsCredentialApp/blob/master/WindowsCredWpfApp/images/FilterTargetsDemo.png]]

## Select and Enter New Password
[[https://github.com/hdouglassjr/WindowsCredentialApp/blob/master/WindowsCredWpfApp/images/UpdatePwdDemo.png]]

## Update Success Message Listing Affected Target(s)
[[https://github.com/hdouglassjr/WindowsCredentialApp/blob/master/WindowsCredWpfApp/images/UpdateSuccessMsg.png]]

[id]:https://github.com/ilyalozovyy/credentialmanagement
[id2]:https://github.com/MahApps
[id3]:https://github.com/MaterialDesignInXAML