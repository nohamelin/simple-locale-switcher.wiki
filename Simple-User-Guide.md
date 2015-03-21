The next is a quite (for the moment) incomplete general guide for the *Simple Locale Switcher* extension (SLS from now on).

It's being written expecting that it can be useful to novice and more knowledgeable users alike, though is assumed that at least the reader has on hand the [related Firefox article in the Mozilla support website](https://support.mozilla.org/kb/install-language-packs-get-more-languages), to avoid repeating some stuff.


*Further introduction details in progress*



Scope of SLS
------------

Of the 3 different native ways to set the *preferred* language for the user interface:

* The [`general.useragent.locale`](http://kb.mozillazine.org/General.useragent.locale) preference,
* The [`intl.locale.matchOS`](http://kb.mozillazine.org/Intl.locale.matchOS) preference (Its use override the above), and
* The [`-UILocale`](https://developer.mozilla.org/en-US/docs/Mozilla/Command_Line_Options#Locale) command-line parameter (Its use overrides the previous two preferences),

SLS exposes you the two first mechanisms mentioned (I haven't found a reliable way to detect programmatically the use of the -UILocale parameter). How it's done is presented now.


Using SLS
---------

After the installation of SLS and the required restart of the application, the following elements are worth taking a immediate look:

* The improved Languages pane in the Add-ons Manager.
* The new Languages toolbar button.
* The SLS preferences window.


### The improved Languages Pane in the Add-ons Manager ###

By default, the Add-ons Manager hides the Languages pane if no language packs are found installed. SLS forces to the Languages pane to be always visible, as a new element is added here: the *languages top bar*.

[![Languages pane](images/addons-manager-languages-pane.png)](images/addons-manager-languages-pane.png)

*Further details in progress*


### The new Languages Toolbar Button ###

The Languages toolbar button isn't added automatically to any toolbar, being necessary [to add it manually from the toolbar palette] (https://support.mozilla.org/kb/customize-firefox-controls-buttons-and-toolbars) if it's required.

![Languages toolbar button] (images/toolbar-button-australis.png)

*Further details in progress*


### The SLS Preferences Window ###

The Preferences/Options window can be accessed from the details view of SLS in the Add-ons Manager:

![Preferences Window] (images/preferences-window.png)

*Further details in progress*


No all the supported preferences of SLS are exposed here. Further information of those few "hidden" preferences can be found in the page [Advanced Hidden Preferences] (Advanced Hidden Preferences).
