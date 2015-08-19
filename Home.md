The purple-facebook plugin is a replacement for the builtin Facebook XMPP plugin. Facebook is in the process of [shutting down](https://developers.facebook.com/docs/chat) their XMPP service, which will inevitably break existing support.

As part of Google Summer of Code 2015, jgeboski is working on a plugin for libpurple to support a the newer Facebook Messenger protocol. The plugin is implemented for the development version of libpurple, purple3, which has yet to be released. The purple-facebook project simply back-ports the purple3 plugin to purple2, which is the released version of libpurple.

It should be noted that this plugin is still a work in progress, and there are many things which still need to be completed. Overall, however, the plugin is largely functional and can be used as a replacement for Facebook support within Pidgin and other clients which use libpurple. See the [TODO](https://github.com/jgeboski/purple-facebook/issues/9) for more information on the progress of the project.

## Basic usage

1. Install the plugin, following either:
    * [Windows][w2] instructions, or
    * [*NIX][w1] instructions
2. Restart pidgin in order to load the plugin
3. Add a new account or modify your existing one with the following details:
  - **Protocol**: `Facebook` (**NOT** `Facebook (XMPP)`)
  - **Username**: Either your email, Facebook username, or phone number will work.
    
    If you previously had
    `username@chat.facebook.com`, remove the `@chat.facebook.com` part.

[w1]: Installing-on-*NIX
[w2]: Installing-on-Windows

## Frequently Asked Questions

#### How do I check the current plugin version?

Go to `Help => Plugin Information` in pidgin.

#### Login fails, the debug window says `jabber: Got a result iq with id`[...]

That's an error from the XMPP plugin. You're not using this one. See step 3 above.

#### The plugin doesn't load on windows

Ensure you're using the `libjson-glib-1.0.dll` provided in the downloads section of this plugin, placed in the correct directory. If you had another one for a different plugin (for example, skypeweb), you can replace it with this one, as they are backwards compatible.

#### How do I "mute" a groupchat?

There's [no support for the server-side "mute" feature](https://github.com/jgeboski/purple-facebook/issues/76#issuecomment-129710666), but this can be solved easily from pidgin.

Two methods, either blacklist a groupchat by saving it and keeping it closed:

* Save the chat you want to mute to the buddy list
* Mark it as persistent
* Close it
* It should still receive the chat messages without popping up, the chat entry in the buddy list will just display as bold

Or whitelist the chats you care about and stop everything else from opening windows:

* Open a few chats that you're interested in and save them to the buddy list
* Mark them as persistent.
* Under the account settings, go to the "Advanced" tab, and uncheck "Open new group chats with incoming messages."

#### After upgrading the plugin, some features that should work (like image thumbnails) seem to be broken

In the **pidgin accounts window**, try deleting this account and re-add it. Reconnect and try again. ([see this comment for the reason behind this](https://github.com/jgeboski/purple-facebook/issues/85#issuecomment-128251981))

If it still doesn't work, [file an issue](https://github.com/jgeboski/purple-facebook/issues/new).

NB: Deleting and re-adding the account will mean you have to move all the buddies back into the groups/contacts you had moved them to previously.

#### I received an email/sms saying I logged in from a new location

This is normal the first time you log in.

* The application name is shown as "facebook for android" (since this plugin connects in the same way as facebook messenger for android).
* The IP shown in the details should match [yours](https://www.google.com/search?q=what+is+my+ip) *(unless your ISP or local network administrator requires using a proxy - if you don't know what a "proxy" is, you don't have one)*
* The location shown is approximate, and might be incorrect.
* In the case of SMS, the notification might arrive with a delay of a few hours.

The "security" tab of the facebook settings has a few interesting sections, such as [app passwords](https://www.facebook.com/settings?tab=security&section=per_app_passwords) (highly recommended for extra security) and [a list of current logged sessions](https://www.facebook.com/settings?tab=security&section=sessions&view). The ones from this plugin are listed in the "messenger" section.