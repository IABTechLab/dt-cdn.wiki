## Integration Process

First please read through the entire [integration guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide).

The expected process for a publisher integration is approximately the following

1. **Publisher** to review all deployment requirements with appropriate internal team members. Your privacy counsel should be reviewing the guidance on changes to your privacy policy and (if applicable) your cookie notice, your legal counsel should be reviewing/executing the Supporting Member agreement, and your technical leadership should read through the entire integration guide.
2. **Publisher** will create a test implementation of the DigiTrust solution, being careful to adequately test on browsers and devices in combination with your full technology environment - client-side and server-side.
3. **Publisher** will update your privacy policy and (if applicable) your cookie notice.
4. **DigiTrust** will then (optionally, at your request) review the technical integration on a publicly visible test page, and your privacy policy updates.
5. **DigiTrust** will assign and provide you with a member ID and site ID for a production deployment.
6. **Publisher** will deploy the javascript tag at a sample rate of 0 for a short time period to ensure no incompatibilities.
7. **Publisher** will then increase the sample rate from 0 to 1 at a rate at which you are comfortable and can ensure no incompatibilities or other issues with monetization. We recommend blocks of `0.25` per day for four days (`0`, `0.25`, `0.50`, `0.75`, `1`).
8. **Publisher** will alert their ad technology platforms that they’ve deployed DigiTrust, and request that the platforms begin passing the encrypted ID within every bid request. This word-of-mouth support is critical for the industry adoption that will ultimately benefit Publishers with increased yield and reduced third-party requests (ID syncs) on your pages.
9. (Throughout Q3 2017) Platforms are expected to integrate to the DigiTrust APIs and utilize the encrypted ID as audience coverage for the ID grows.
10. (Q4 2017/Q1 2018 timeframe, depending on publisher cooperation) Publishers will determine and communicate to their licensed ad tech platforms a date at which point they expect those platforms to turn off ID syncs on publisher pages.

## Technical Recommendations

* [Subresource integrity](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity): we recommend to ensure that you test and launch on a specific DigiTrust release which subsequently cannot be altered by DigiTrust or any other party. We'll do our best to keep you informed about new releases, and we recommend you strive to update the code on your pages.
* **Extensive testing**: we understand there is a lot of technology running on your pages already, and therefore recommend testing each release to ascertain that no incompatibilities exist between DigiTrust technology and the technology from your existing ad tech partners.
* **SSL**: we recommend serving content exclusively over SSL. Chrome will be deploying an update at some point (was supposed to be M59 so we expect it may not be M60?) that eliminates client-side encryption functionality within the browser if the web site is not SSL (https) enabled. This presents a challenge for DigiTrust because we encrypt the user token/ID client-side, and if you’re not SSL we may have to introduce a network request for encryption.