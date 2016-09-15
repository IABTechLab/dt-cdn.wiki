## Background

DigiTrust is designed to provide

1. an anonymous, persistent and secure identifier for publishers and trusted third parties on all browser platforms, including those which do not support third party cookies by default
2. publisher visibility and choice around ad blockers

## Publisher Integration

The reference version of the tag is available at `http://cdn.digitru.st/prod/v1/digitrust.js` or `https://cdn.digitru.st/prod/v1/digitrust.js`. Publishers are welcome to download this tag and host themselves. Note however that we frequently release new features which may require upgrading.

The javascript tag is either added to the page as a `<script>` element

```
 <script src="//cdn.digitru.st/prod/v1/digitrust.js"></script>
 <script type="text/javascript">
  DigiTrust.initialize({
    member: 'nQjyizbdyF',
    site: "FL6whbX1IW",
    adblocker: {
      detection: true,
      blockContent: false,
      detectedCallback: function () { console.log('Ad blocker detected'); },
       }
     },
     function (digiTrustResult) {
       console.log(digiTrustResult);
     });
 </script>
```

Or programmatically added to the DOM

```
<script type="text/javascript">
(function() {
  var s, r, t;
  r = false;
  s = document.createElement('script');
  s.type = 'text/javascript';
  s.src = "//cdn.digitru.st/prod/v1/digitrust.js";
  s.onload = s.onreadystatechange = function() {
    if ( !r && (!this.readyState || this.readyState == 'complete') )
    {
      r = true;
      DigiTrust.initialize(
      {
       member: "nQjyizbdyF",
       site: "FL6whbX1IW",
       adblocker: {
        detection: true,
        blockContent: false,
        detectedCallback: function () { console.log('Ad blocker detected'); },
       }
      },
      function(digiTrustResult) {
       console.log(digiTrustResult);
      });
    }
  };
  t = document.getElementsByTagName('script')[0];
  t.parentNode.insertBefore(s, t);
}());
</script>
```

Behavior is exposed in the `DigiTrust.initialize` method:

```
DigiTrust.initialize = function (options, callback) {
 ...
};
```

### Parameters

| Name | Description | Type | Required | Default | Example(s) |
| ---- | ----------- | ---- | -------- | ------- | ---------- |
| options.member | Unique member identifier | string | yes | n/a | nQjyizbdyF |
| options.site | A unique site identifier, such as the domain or an ad server ID | string | yes | n/a | FL6whbX1IW |
| adblocker.detection | should adblock detection run | boolean | no | false | true, false |
| adblocker.blockContent | should content be blocked if an ad blocker is present | boolean | no | false | true, false |
| adblocker.detectedCallback | callback in the event of an ad blocker | function | no | n/a | function() { alert("ad blocker detected"); } |
| adblocker.userMessage | adblock detection popup text | string | no | n/a | "Did you know advertising pays for this brilliant content?" |
| adblocker.popupFontColor | adblock detection popup font color | string | no | n/a | #FFFFFF |
| adblocker.popupBackgroundColor | adblock detection popup background color | string | no | n/a | #FFFFFF |
| adblocker.logoSrc | adblock detection popup partner logo | string | no | n/a | https://website.com/logo.png |
| adblocker.logoText | adblock detection popup partner name | string | no | n/a | The Partner Group |
| adblocker.pictureSrc | adblock detection popup custom picture | string | no | n/a | https://website.com/picture.png |


## Third Party Integration

```
DigiTrust.getUser = function (options, callback) {
 ...
};
```

#### Parameters


| Name | Description | Type | Required | Default | Example(s) |
| ---- | ----------- | ---- | -------- | ------- | ---------- |
| options.member | Unique member identifier | string | yes | n/a | h89wWpG06u |

#### Return Value

The return value is an IdentityResponse object. An Identity object is included if one can be read from publisher cookies.

### Examples

#### Synchronous

```
var identityResponse = DigiTrust.getUser( );
```

In this model, no callback function is provided, and if an identity is available via low-latency/synchronous methods, it is returned within the Identity Response object.

#### Asynchronous

```
DigiTrust.getUser( { }, function(identityResponse) {
});
```

In this example a callback function is provided. The behavior is to provide an Identity Response object to the callback after communicating with the digitru.st hosted invisible iframe.

## Objects

### Identity

An Identity object is the primary container for attributes persisted within the browser.

#### Attributes

| Name | Description | Type | Always Provided | Example(s) |
| ---- | ----------- | ---- | --------------- | ---------- |
| **id** | Unique device identifier | 64-bit unsigned integer which is hex encoded, encrypted via RSA and base-64 encoded (string) | no | I4BqU1pVJzFNx56C2oA5XQm4msH6DL6+Cuahq8li7arKdK6Tmn4XonA5EunPpwi/M4XRdo6KbFErcCgAAoDu8KjX1cCTzdDcvaXRHgj3a+fHxxSNFjMDf77SHpYq3Gr1/RwYa+Ddo1JgYFB1cCP5Yw6nOSMQnKhFX3suC1YWIql6GCZT/pyEl5XlA2jS/DkiTQnviKdMcBs4dJbsngyzPMsAsC6XaghM6HwL4PoKjA5OeIl0HOWfBnDyj9QQUVxAk3SBy3zuqcPwANFvywMtB9xKw4smldVwhGcRXy+3+QbiYcGC7IuWP0kehpkjhpzUPh4YmI/upYTZpfW8qea6nw== |
| **keyv** | Key version used to encrypt the id | integer | yes | 1 |
| **privacy** | Device privacy settings | Privacy object | yes | See the Privacy object below |

#### Example

```
{
 "id":"I4BqU1pVJzFNx56C2oA5XQm4msH6DL6+Cuahq8li7arKdK6Tmn4XonA5EunPpwi/M4XRdo6KbFErcCgAAoDu8KjX1cCTzdDcvaXRHgj3a+fHxxSNFjMDf77SHpYq3Gr1/RwYa+Ddo1JgYFB1cCP5Yw6nOSMQnKhFX3suC1YWIql6GCZT/pyEl5XlA2jS/DkiTQnviKdMcBs4dJbsngyzPMsAsC6XaghM6HwL4PoKjA5OeIl0HOWfBnDyj9QQUVxAk3SBy3zuqcPwANFvywMtB9xKw4smldVwhGcRXy+3+QbiYcGC7IuWP0kehpkjhpzUPh4YmI/upYTZpfW8qea6nw==",
 "keyv": 1,
 "privacy":
  {
   "optout": false
  }
}
```

#### ID Values

The `id` field is produced in the browser approximately with

```
var id = "";
var buffer = new Uint32Array(2);
crypto.getRandomValues(buffer);
for (var i in buffer) {
 id = id + buffer[i].toString(16);
}
```

Note that
* this is intended to provide 64 bits of entropy
* values may exceed Long.MAX_VALUE in java (it is unsigned) or similar constructs in other languages
* this value is RSA-encrypted at all times outside of the digitru.st cookie space

### Privacy

The Privacy object includes all privacy related settings attached to a given device.

#### Attributes

| Name | Description | Type | Always Provided | Example(s) |
| ---- | ----------- | ---- | --------------- | ---------- |
| optout | whether or not the user has opted out | boolean | yes | false,true |
| consent | Explicit or implicit consent to tracking | object | no | |
| consent.time | Timestamp of last notification | long | no | 1384560195256 |

#### Example

```
{
 "optout": false,
 "consent": {
  "time": 1384560195256
 }
}
```

### Identity Response

An identity response object is provided in the `initialize()` callback.

#### Attributes

| Name | Description | Type | Always Provided | Example(s) |
| ---- | ----------- | ---- | --------------- | ---------- |
| success | Indicator of success or failure | boolean | yes | true, false |
| identity | The persisted device identity | Identity object | no | See below |

### DigiTrust Opt Out

An API for third parties (partners) to communicate an opt-out into the system. 
*Warning: Partner is responsible for verifying that they indeed requested an opt out (e.g. setting a 1 minute timeout for receiving opt-outs from DT for a certain user), the partner's "decrypting" server MUST not be fooled by malicious requests.*


#### Client Functions
```
DigiTrust.optOut(options, callback);
DigiTrust.optOutSol(options, callback);
```

#### Client Flow & Sample Implementation
Partner (owning DigiTrust private key) uses DigiTrust.optOut to receive a challenge (a public-key encrypted string) from DigiTrust. Partner solves challenge on their own server, and uses DigiTrust.optOutSolution to verify their own identity with DigiTrust (since partner owns private key, and can solve the challenge), and fully opts out the user.
```
DigiTrust.optOut({}, function(optOutResponse){
    if (optOutResponse.success) {
        // (1) Partner calls their own API to decrypt "optOutResponse.challenge"
        var decryptedChallengeString = Your3rdPartyDecryptAPI(optOutResponse.challenge);
        // (2) Partner sends solution back to DigiTrust for verification
        DigiTrust.optOutSolution({ solution: decryptedChallengeString}, function(optOutSolutionResponse){
            if (optOutSolutionResponse.success) {
                console.log('User has been opted out');
            } else {
                console.log('OptOutSolution Error', optOutSolutionResponse.errorMessage);
            }
        });
    } else {
        console.log('OptOut Error', optOutResponse.errorMessage);
    }
});
```