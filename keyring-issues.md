When you launch Tuba, it searches the default keyring on your system for previously saved accounts. Due to a combination of an older version of `gnome-keyring` assuming the default keyring is named `login` and some distributions using a different default keyring name, it can fail and prevent you from proceeding further.

## Fix

You can fix this by creating a new password keyring named `login` using Passwords and Keys (seahorse) or KWalletManager:

1. Select "Password keyring" from the menu at the top-left

![image](https://github.com/GeopJr/Tuba/assets/18014039/cbaa3655-3e0f-4fd1-b005-caad7d6a362f)

2. Input `login` on the modal that showed up

![image](https://github.com/GeopJr/Tuba/assets/18014039/c413da8e-e255-4173-8200-d7e98af01f9a)

3. Set a password (recommended but not required - leaving it empty will store keys unencrypted)

![asdsad](https://github.com/GeopJr/Tuba/assets/18014039/d89dc09f-c0b2-4a6f-90cc-752300f4eac3)

## `login` doesn't show up in Passwords and Keys (seahorse) after creating it

- Try rebooting your device
- If that didn't work, follow the following steps with caution:

1. Run `killall -9 gnome-keyring-daemon`

:warning: The following will delete your `login` keyring, do **not** proceed if you are not absolutely sure that no other important apps used it otherwise you might not be able to login back into them :warning:

2. Delete the following file `.local/share/keyrings/login.keyring`
3. Repeat the steps at [the first section of this page](#fix) to re-create the `login` keyring
4. Reboot your device

> This guide was originally written by [@chri2](https://github.com/chri2) on https://github.com/GeopJr/Tuba/issues/117#issuecomment-1534317432
