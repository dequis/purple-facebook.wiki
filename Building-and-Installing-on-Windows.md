### Installing on Windows

1. Download: [libjson-glib-1.0.dll][dl1]
2. Copy the downloaded `libjson-glib-1.0.dll` to `C:\Program Files\Pidgin`
3. Download the latest `libfacebook.dll` from the [releases][dl2]
4. Copy the downloaded `libfacebook.dll` to `C:\Program Files\Pidgin\plugins`
5. Restart pidgin
6. Add a new account or modify your existing one with the following details:

    * Protocol: "Facebook" (**NOT** "Facebook (XMPP)")
    * Username: Either your email, facebook username or phone will work. If you
      had "username@chat.facebook.com", remove the "@chat.facebook.com" part.


Note: `Program Files` will be `Program Files (x86)` on 64-bit Windows.

[dl1]: https://github.com/jgeboski/purple-facebook/releases/download/downloads/libjson-glib-1.0.dll
[dl2]: https://github.com/jgeboski/purple-facebook/releases

### Building on Windows

Note that this section is only relevant for developers. See the previous installation section for installing the plugin in windows.

These instructions are simply a continuation of the ones provided by pidgin. Start by setting up a built pidgin source tree in `$PIDGIN_DEV_ROOT/win32-dev/pidgin-2.10.11`.

See: https://developer.pidgin.im/wiki/BuildingWinPidgin

Download and extract glib:
- Download: [glib-dev_2.28.8-1_win32.zip][dl3]
- Download: [gettext-runtime-dev_0.18.1.1-2_win32.zip][dl4]
- Download: [zlib-dev_1.2.5-2_win32.zip][dl5]
- Extract all zips to `$PIDGIN_DEV_ROOT/win32-dev/glib-2.28.8`

Download and extract json-glib:
- Download: [json-glib-0.14.tar.gz][dl6]
- Extract to `$PIDGIN_DEV_ROOT/win32-dev/json-glib-0.14`

Compile the plugin:

    $ cd $PIDGIN_DEV_ROOT/purple-facebook #-<version>
    $ ./update  # not required for dist tarballs
    $ make -f Makefile.mingw install
    $ cp win32-install-dir/plugins/libfacebook.dll C:/Program Files/Pidgin/plugins  # alternatively: Program Files (x86)

[dl3]: http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib-dev_2.28.8-1_win32.zip
[dl4]: http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/gettext-runtime-dev_0.18.1.1-2_win32.zip
[dl5]: http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/zlib-dev_1.2.5-2_win32.zip
[dl6]: https://github.com/jgeboski/purple-facebook/releases/download/downloads/json-glib-0.14.tar.gz