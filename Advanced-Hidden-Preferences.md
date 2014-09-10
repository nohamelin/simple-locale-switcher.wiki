The following preferences aren't exposed thought the regular UI or the preferences window of Simple Locale Switcher (SLS from now on); they can be useful to a few advanced users.

The format given here for the preferences is the one necessary for adding them to a personal [`user.js`](http://kb.mozillazine.org/User.js_file) file.


applyOnQuit.*
-------------

```JavaScript
user_pref("extensions.simplels.applyOnQuit.matchOS", false);
user_pref("extensions.simplels.applyOnQuit.locale", "en-US");
```
Both preferences don't exist by default. During the shutdown of the application their values are copied to **intl.locale.matchOS** and **general.useragent.locale**, respectively, and then they are reset.


provider
--------

```JavaScript
user_pref("extensions.simplels.provider", "global");
```
The name of the internal package from which the list of available locales is obtained. This value can be changed to any other chrome package [registered as a locale provider](https://developer.mozilla.org/docs/Chrome_Registration) via a manifest file. For example, the value **simplels** lets you to switch between all the languages to which SLS is translated:

![Having a custom provider] (images/toolbar-button-custom-provider.png)

Packages unknown for the application, or packages without locales associated to them will be ignored.

Note that the *User Interface Language* window always will pick up the list of available locales from the default global provider, leaving, for the moment, only to the toolbar button respecting it.

Changes to this preference are detected and applied immediately.
