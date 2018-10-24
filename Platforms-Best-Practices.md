Ad tech platforms have approximately four methods in which to integrate DigiTrust as an identity provider.

While the number of publishers hosting and deploying the primary DigiTrust javascript continues to grow, the recommended implementation for platforms is to:

1. Retrieve the DigiTrust ID via javascript where it exists by calling `DigiTrust.getUser()` when the `DigiTrust` namespace is present. We recommend the synchronous version of `getUser()` - which relies exclusively on cookies in the publisher domain - for low latency reads.
2. If the ID does not exist, either:
    1. Spawn the DigiTrust javascript as part of an ad tag, and either synchronously or asynchronously call `getUser()`. See the [integration guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide) for guidance on how to do this. OR;
    2. Work with DigiTrust to receive a DNS CNAME for a subdomain of .digitru.st to gain direct access to read and write identity cookies. See the [Cookies for Platforms](https://github.com/digi-trust/dt-cdn/wiki/Cookies-for-Platforms) page for background on this approach.
3. Integrate into user sync systems to push DigiTrust identity into platform cookies or server side user storage. This approach is detailed below. It is recommended for platforms to store the ID in their match tables to enable ID resolution and to gain insight into of coverage of the DigiTrust ID versus proprietary IDs. This will inform long-term decisioning to switch off user syncing with other DigiTrust members.
4. Share the DigiTrust ID in an un-encrypted format with other DigiTrust members only. It may be shared with non-members in encrypted form but this is not essential. Exchanges and SSP’s should [decrypt the ID](https://github.com/digi-trust/dt-cdn/wiki/ID-encryption) and share it with DSPs and other partners in un-encrypted form. Details on how to share the ID via open RTB can be found on the [OpenRTB extension page](https://github.com/digi-trust/dt-cdn/wiki/OpenRTB-extension).

### User Sync

In this approach, an ad tech provider deploys an invisible iframe broadly over their publisher base within an existing "user sync" infrastructure. This iframe would (1) source the DigiTrust javascript following the Integration Guide; (2) asynchronously read an encrypted ID (and privacy settings) via the javascript API; and (3) push the unencrypted DigiTrust ID into platform cookie space or other user storage.

#### Example

First an iframe would be broadly deployed across the publisher base using existing user sync infrastructure. We recommend applying a frequency cap on this iframe of no more than once per day (as well as a slow ramp up).

```
<iframe width="0" height="0" src="https://cdn.exchange.com/user-sync/digitrust.html></iframe>
```

The contents of this iframe would simply look for a DigiTrust identity and either (a) push into an existing user storage system; or (b) write into a cookie (using javascript), which would be in the ad tech provider's cookie space (because of the iframe domain) and subsequently readable at targeting time.

```
<html>
 <body id="body-id">
  <script src="https://cdn.digitru.st/prod/1.5.15/digitrust.js"
          integrity="sha384-VqdXgwI1xFWlG4btpNyHIRRarl/3BNtl5rrsZD9QG6nbxHkb3Np3XZswnObveVhJ"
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