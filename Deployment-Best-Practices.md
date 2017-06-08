## Publishers

### Integration

* [Subresource integrity](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity): we recommend to ensure that you test and launch on a specific DigiTrust release which subsequently cannot be altered by DigiTrust or any other party. We'll do our best to keep you informed about new releases.
* Extensive testing: we recommend extensively testing each release on the devices and platforms which cover the bulk of your traffic or monetization. Ensure that no incompatibilities exist between DigiTrust and the ad tech providers on whom you rely.
* Gradual deployment: we recommended using the `sample` parameter to perform a slow ramp up. Start with a value of 0 and increase to 1.0 over the course of a week (or so).
* SSL: we recommend serving content exclusively over SSL.

## Platforms

Ad tech platforms have approximately three methods in which to integrate DigiTrust as an identity provider.

1. Spawn the DigiTrust javascript as part of an ad tag, and either synchronously or asynchronously call `getUser()`. See the [integration guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide) for guidance on how to do this.
2. Rely on publishers to host and deploy the primary javascript, and call `DigiTrust.getUser()` if the `DigiTrust` namespace is present. We recommend the synchronous version of `getUser()` - which relies exclusively on cookies in the publisher domain - for low latency reads.
3. Integrate into user sync systems as an iframe to push DigiTrust identity into platform cookies or other user storage. This approach is detailed below.

### User Sync

In this approach, an ad tech provider deploys an invisible iframe broadly over their publisher base within an existing "user sync" infrastructure. This iframe would (1) source the DigiTrust javascript following the Integration Guide; (2) asynchronously read an encrypted ID (and privacy settings) via the javascript API; and (3) push the DigiTrust ID into platform cookie space or other user storage.

#### Example

First an iframe would be broadly deployed across the publisher base using existing user sync infrastructure. We recommend applying a frequency cap on this iframe of no more than once per day (as well as a slow ramp up).

```
<iframe width="0" height="0" src="https://cdn.exchange.com/user-sync/digitrust.html></iframe>
```

The contents of this iframe would simply look for a DigiTrust identity and either (a) push into an existing user storage system; or (b) write into a cookie (using javascript), which would be in the ad tech provider's cookie space (because of the iframe domain) and subsequently readable at targeting time.

```
<html>
 <body id="body-id">
  <script src="https://cdn.digitru.st/prod/1.3.2/digitrust.js"
    integrity="sha384-ebTQsQVmjAVXFLDiwgSiYWUB8iODuQEto7MI1Jzvx533CV9s+2a520G6BcfGoHmU"
    crossorigin="anonymous"></script>
  <script type="text/javascript">
   DigiTrust.initialize({
       member: 'nQjyizbdyF',
       site: "FL6whbX1IW"
     },
     function (r) {
       if (r.success) {
         var elem = document.createElement("img");
         elem.setAttribute(
           "src",
           "https://sync.exchange.com/provider/digitrust/"
             + "?dtid=" + encodeURIComponent(r.identity.id)
             + "&dtoptout=" + r.identity.privacy.optout);
         elem.setAttribute("height", "0");
         elem.setAttribute("width", "0");
         document.getElementById("body-id").appendChild(elem);
       }
     });
  </script>
 </body>
</html>
```