For our purposes a publisher is a producer of web content with ties into the programmatic ecosystem who would like to support the DigiTrust mission to reduce third party pixels.

In some cases this may not actually represent the actual publisher but rather a representative acting on their behalf with an ability to modify pages through an ad server or tag manager.

A publisher integration consists of two parts
1. Javascript tag
2. Working with partners

### Javascript Tag

Publishers are expected to deploy the javascript tag directly on page or via tag manager. It should execute _prior_ to any ad requests and should not be within an iframe.

```
<script src="https://cdn.digitru.st/prod/1/digitrust.min.js"></script>
<script type="text/javascript">
DigiTrust.initialize({
  member: "nQjyizbdyF",
  site: "FL6whbX1IW",
  redirects: true
});
</script>
```

* The production values to use for `member` and `site` will come from the DigiTrust team upon signing the agreement.
* The values used for `member` and `site` _do not_ need to be unique to the site (domain) or publisher. We simply need a signal of the responsible party.
* See the [Integration Guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide) for more detail.
* ❗️Note that the `redirects` parameter will enable _rewriting links_ to route the browser through .digitru.st on some cycle. This is off by default (without the `redirects: true` above); please test this behavior to ensure no adverse effects!

### Working with Partners

In addition to deploying the javascript, please work with monetization platforms to ensure the complete `DTID` flow works from page through ad request.