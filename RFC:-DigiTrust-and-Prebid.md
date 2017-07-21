The goal is to make DigiTrust available as part of the Prebid.js Download page. However, there are pieces of that infrastructure that won't be ready for that integration for several months at best (Prebid 1.0). In the interim, this document provides a set of instructions for publishers and integrators to manually pull the DigiTrust code into their Prebid builds.

1. Prepare the base Prebid file as usual, ie either (a) build from a locally-cloned git repo; or (b) receive the email package from the Prebid Download page.

2. Download the DigiTrust code:
```
curl -o digitrust.js http://cdn.digitru.st/prod/1/digitrust.min.js
```

3. The DigiTrust code must be loaded first, so prepend the digitrust.js file to the top of the Prebid build file. e.g.
cat digitrust.min.js build/dist/prebid.js > build/dist/prebid_digitrust.js

4. Append the following code to the end of the file:
```
DigiTrust.initialize({
  member: "PUBLISHER_DIGITRUST_MEMBER_ID",
  site: "PUBLISHER_DIGITRUST_SITE_ID",
  redirects: true
});
var identityResponse = DigiTrust.getUser({
  "member": "PUBLISHER_DIGITRUST_MEMBER_ID"
});
if (identityResponse && identityResponse.success) {
  pbjs.digiTrustId=identityResponse;
}
```

**Note** that the `redirects` option to `DigiTrust.initialize()` may be set to `false` in order to disable the link-rewriting behavior to acquire a first party cookie context.

5. The combined Prebid/DigiTrust file is now ready to follow your normal acceptance process.