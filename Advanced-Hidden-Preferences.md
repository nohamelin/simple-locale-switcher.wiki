## applyOnQuit.*

```JavaScript
user_pref("extensions.simplels.applyOnQuit.matchOS", false);
user_pref("extensions.simplels.applyOnQuit.locale", "en-US");
```
Both preferences don't exist by default. Their values are applied to **intl.locale.matchOS** and **general.useragent.locale**, respectively, just before the application's shutdown, and then they are reset.
