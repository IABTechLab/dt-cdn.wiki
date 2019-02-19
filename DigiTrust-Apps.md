# DigiTrust Apps

**Note that this is a draft spec.**
Apps has been deprecated and removed from the DigiTrust Library. This page will be removed soon.

## Overview

There is a desire for innovation on top of the DigiTrust platform - for publishers and third parties to build unique applications which provide new monetization models.

These apps are "installed" and configured by the publisher (and the user) and execute within the browser. It is assumed that most apps will serve resources on domains other than the publisher or digitru.st.

Apps will only execute when an ad blocker is detected.

If a user has not previously selected an app, the ad blocker dialogue and app selection screen is presented.

If a user has previously selected an app for the active "site", (1) that app is activated (and the ad blocker lightbox is _not_ displayed), and (2) a minimal windowshade is presented to provide a reminder of the selected app and allow for app reselection.

A user choice of a particular app is isolated to a single site.

Only one app is activated on any single page view.

Some of the apps in mind include

* micropayments instead of advertising
* preferred formats ad/or sizes, such as native only
* display a video interstitial every n page views

with more detail [described here](http://wiki.rubiconproject.com/display/CABA/Sandbox+Functional+Design+Thinking).

### Publishers

#### App Manifest

The app manifest is deployed by a publisher and enumerates installed applications.

The manifest is provided as an argument to `DigiTrust.initialize()`.

```
DigiTrust.initialize({
  member: 'nQjyizbdyF',
  site: "example.com",
  adblocker: {
      blockContent: false
  },
  apps: {
   manifest: "https://example.com/dt/manifest.json"
  }
});
```

**Note** that the `manifest.json` resource may need working CORS headers for apps to operate properly.

##### Example Manifest

``` 
{
 "apps":[
  {
   "name": "BitFoo",
   "description": "BitFoo allows for bitcoin-based microtransactions to access our content.",
   "behavior": "http://foobar.com/bitfoo/behavior.js",
   "icon": {
    "w": 16,
    "h": 16
    "url": "https://foobar.com/img.png"
   },
   "options": { }
  },
  {
   "name": "FivePlay",
   "description": "FivePlay plays a video every few page views.",
   "behavior": "http://foobar.com/reverr/behavior.js",
   "icon": {
    "w": 16,
    "h": 16
    "url": "https://foobar.com/raverr.png"
   },
   "options": {
    "page-views": 10
   }
  }
 ]
}
```

### Developers

#### Behaviors

The entry point for DigiTrust apps is the javascript deployed at the URL in the `behavior` option within the publisher app manifest.

This script is executed once on each page view.

**Note** that this resource should have proper [CORS headers](http://enable-cors.org/) for cross-domain javascript.

Scripts may access public methods exposed by the platform, for example `DigiTrust.getUser()`.

Apps are expected to abide by modern Javascript best practices, for example not using the global namespace for variables or state.

Scripts may register a callback listener to several hooks exposed by the platform.

```
DigiTrust.addListener("page-view", function(args) {
 console.log("Page views: " + args.pageViews);
});
```

##### Enabled

An `enable` event is called once when a user enables a particular app for a particular site. If a user disables the app, then later enables it again, the `enable` event will be called again.

Callback Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| identity | Identity | A DigiTrust identity object |
| preferences | Preferences object | A user's explicit preferences on ad formats, sizes, etc. Details TBD |
| context | Context object | Context including the publisher, site and the page URL |

*Example*

```
enable( {
  identity: {
   "id":"1c7f11fa5d3129fa",
   "privacy": {
    "optout": false
   },
  },
  "preferences": {
  },
  "context": {
    "publisher": "nQjyizbdyF",
    "site": "FL6whbX1IW",
    "url": "http://example.com/news/foo.html"
  }
});
```

*Usage*

```
DigiTrust.addListener("enable", function (args) {});
```

##### Disabled

A `disable` event is called when a user choosed to disable a particular app on a particular site.

Callback Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| identity | Identity | A DigiTrust identity object |
| preferences | Preferences object | A user's explicit preferences on ad formats, sizes, etc. Details TBD |
| context | Context object | Context including the publisher, site and the page URL |

*Example*

```
disable( {
  identity: {
   "id":"1c7f11fa5d3129fa",
   "privacy": {
    "optout": false
   },
  },
  "preferences": {
  },
  "context": {
    "publisher": "nQjyizbdyF",
    "site": "FL6whbX1IW",
    "url": "http://example.com/news/foo.html"
  }
});
```

*Usage*

```
DigiTrust.addListener("disable", function (args) {});
```

##### Page View

A `page-view` event is called once for each page view.

Callback Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| identity | Identity | A DigiTrust identity object |
| preferences | Preferences object | A user's explicit preferences on ad formats, sizes, etc. Details TBD |
| context | Context object | Context including the publisher, site and the page URL |
| views | integer | Count of page views on the active site within the last 24 hour period |

*Example*

```
pageView( {
  identity: {
   "id":"1c7f11fa5d3129fa",
   "privacy": {
    "optout": false
   },
  },
  "preferences": {
  },
  "context": {
    "publisher": "nQjyizbdyF",
    "site": "FL6whbX1IW",
    "url": "http://example.com/news/foo.html"
  },
  views: 12
})
```

*Usage*

```
DigiTrust.addListener("page-view", function (args) {});
```

#### Example App

```
!function (DigiTrust) {
  // set up my vars, state etc within the function closure

  DigiTrust.addListener("enable", function () {});

  DigiTrust.addListener("page-view", function () {});

  DigiTrust.addListener("disable", function () {});

}(window.DigiTrust);
```