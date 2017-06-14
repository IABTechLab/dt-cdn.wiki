## Integration Process

First please read through the entire [integration guide](https://github.com/digi-trust/dt-cdn/wiki/Integration-Guide).

The expected process for a publisher integration is approximately the following

1. Publisher: policy and technical review;
2. DigiTrust: privacy and policy review;
3. Publisher: technical review of the DigiTrust solution. Test on the browsers and devices which you support on test page(s) representative of your real-world content, CMS, and ad serving environment.
4. DigiTrust: review the integration on a publicly visible test page.
5. DigiTrust: assign a member ID and site ID for a production deployment;
6. Publisher: deploy the javascript tag at a sample rate of `0` for a short time period to ensure no incompatibilities;
7. Publisher: increase the sample rate from `0` to `1` at a rate at which you are comfortable and can ensure no incompatibilities or other issues with monetization. We recommend blocks of `0.25` per day for four days (`0`, `0.25`, `0.50`, `0.75`, `1`).
8. Platforms will take advantage as they integrate to the DigiTrust APIs and as the base grows.

## Technical Recommendations

* [Subresource integrity](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity): we recommend to ensure that you test and launch on a specific DigiTrust release which subsequently cannot be altered by DigiTrust or any other party. We'll do our best to keep you informed about new releases.
* Extensive testing: we recommend extensively testing each release on the devices and platforms which cover the bulk of your traffic or monetization. Ensure that no incompatibilities exist between DigiTrust and the ad tech providers on whom you rely.
* SSL: we recommend serving content exclusively over SSL.