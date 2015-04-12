The next is a quite (for the moment) incomplete general guide for the Simple Locale Switcher extension (SLS from now on).

It's being written expecting that it can be useful to novice and more knowledgeable users alike, though is assumed that at least the reader has on hand the [related Firefox article in the Mozilla support website](https://support.mozilla.org/kb/install-language-packs-get-more-languages), to avoid repeating some stuff.


*Further introduction details in progress*



Scope of SLS
------------

Of the 3 different native ways to set the preferred language for the user interface:

* The [`general.useragent.locale`](http://kb.mozillazine.org/General.useragent.locale) preference
* The [`intl.locale.matchOS`](http://kb.mozillazine.org/Intl.locale.matchOS) preference
* The [`-UILocale`](https://developer.mozilla.org/en-US/docs/Mozilla/Command_Line_Options#Locale) command-line option

…SLS exposes the first two (support for `-UILocale` by SLS is [desired but currently stalled](https://github.com/nohamelin/simple-locale-switcher/issues/7)). How it's done is presented below.


Using SLS
---------

After the installation of SLS and the required restart of the application, the following elements are worth taking an immediate look:

* The improved Languages pane in the Add-ons Manager.
* The new Languages toolbar button.
* The SLS preferences window.


### The improved Languages Pane in the Add-ons Manager ###

By default, the Add-ons Manager hides the Languages pane if no language packs are found installed. SLS forces to the Languages pane to be always visible, as a new element is added here: the *languages top bar*.

[![Languages pane](images/addons-manager-languages-pane.png)](images/addons-manager-languages-pane.png)

*Further details in progress*


### The new Languages Toolbar Button ###

The Languages toolbar button provides fast access to most of the supported actions. It isn't added by default to any toolbar, so you have [to drag it from the toolbar palette] (https://support.mozilla.org/kb/customize-firefox-controls-buttons-and-toolbars) to make it accesible.

Clicking the button displays of a popup menu:
![Languages toolbar button] (images/toolbar-button-australis.png)

* The *Manage Languages…* command will take you to the Languages pane of the Add-ons Manager previously commented.
* The *Get More Language Packs…* command opens a new tab with a webpage from where compatible language packs can be downloaded and installed. *Further details in progress*
* The *Restart After to Switch Language* item works as a checkbox: having it enabled when any language entry from the next group is picked up **will restart the whole application**; there isn't confirmation dialog. After the restart, your windows and tabs from the previous session will be restored (excepting those using [private browsing](https://support.mozilla.org/kb/private-browsing-use-firefox-without-history)), and some data can be lost anyway (e.g. text in web forms), so be cautious with it.

  Use this option to ensure that a new selected language is applied to all current windows. Also note that it applies only to language switching via the button, not other ways.

*Further details in progress*



### The SLS Preferences Window ###

The Preferences/Options window can be accessed from the details view of SLS in the Add-ons Manager:

![Preferences Window] (images/preferences-window.png)

*Further details in progress*


No all the supported preferences of SLS are exposed here. Further information of those few "hidden" preferences can be found in the page [Advanced Hidden Preferences] (Advanced Hidden Preferences).
