## Integration Process

First please read through the entire [integration guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide).

Publishers can deploy the primary DigiTrust Javascript directly on the page as a `<script>` element directly, using a CMS/tag manager, or programmatically via javascript. This should execute before any ad serving, allowing for ad tech platforms to access the DigiTrust ID via API. Instructions to implement DigiTrust as part of a pre-bid package can be found [at prebid.org](http://prebid.org/dev-docs/modules/digitrust.html).

The expected process for a publisher integration is the following

1. **Publisher** to review all deployment requirements with appropriate internal team members. Your privacy counsel should be reviewing the guidance on changes to your privacy policy and (if applicable) your cookie notice, your legal counsel should be reviewing/executing the [Supporting Member agreement](http://www.digitru.st/wp-content/uploads/2016/01/Digitrust-Supporting-Member-Agreement-7-June-2017-1.docx) (.docx), and your technical leadership should read through the entire integration guide.
2. **Publisher** will create a test implementation of the DigiTrust solution, being careful to adequately test on browsers and devices in combination with your full technology environment - client-side and server-side.
3. **Publisher** will update your privacy policy and (if applicable) your cookie notice.
4. **DigiTrust** will then (optionally, at your request) review the technical integration on a publicly visible test page, and your privacy policy updates.
5. **DigiTrust** will assign and provide you with a member ID and site ID for a production deployment.
6. **Publisher** will deploy the javascript tag at a sample rate of 0 for a short time period to ensure no incompatibilities.
7. **Publisher** will then increase the sample rate from 0 to 1 at a rate at which you are comfortable and can ensure no incompatibilities or other issues with monetization. We recommend blocks of `0.25` per day for four days (`0`, `0.25`, `0.50`, `0.75`, `1`).
8. **Publisher** will alert their ad technology platforms that they’ve deployed DigiTrust, and request that the platforms begin passing the encrypted ID within every bid request. This word-of-mouth support is critical for the industry adoption that will ultimately benefit Publishers with increased yield and reduced third-party requests (ID syncs) on your pages. A full list of members and their deployment status can be found [here](http://www.digitru.st/member-status/).
9. As the ID gains broader coverage through publisher and platform deployments, publishers should align with their platform partners on a date to switch off user ID syncs. This should happen when the platform sees broader coverage of the DigiTrust ID than their proprietary ID.

## Technical Recommendations

* [Subresource integrity](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity) (SRI): while we recommend linking to a major version number of the DigiTrust javascript (`/1/`), sensitive publishers linking to a specific release (such as `/1.5.10/`) should use SRI to ensure that the linked asset does not change after integration. Please see the section on [semantic versioning and subresource integrity](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide#semantic-versioning-and-subresource-integrity) in the integration guide.
* **Extensive testing**: we understand there is a lot of technology running on your pages already, and therefore recommend testing each release to ascertain that no incompatibilities exist between DigiTrust technology and the technology from your existing ad tech partners.
* **SSL**: we recommend serving content exclusively over SSL. Chrome no longer supports client-side encryption functionality within the browser if the web site is not SSL (https) enabled. This presents a challenge for DigiTrust because we encrypt the user token/ID client-side, and if you’re not SSL we will have to introduce a network request for encryption.