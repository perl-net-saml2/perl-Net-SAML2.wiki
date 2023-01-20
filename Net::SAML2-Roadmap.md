# Net::SAML2 Roadmap

Also known as the things we have an interest in working on or have an interest in you working on.

| Component | Priority | Description | Status | Implementer |
| --- | --- | --- | --- | --- |
| Net::SAML2::Binding::POST | Low | [Implement functionality to POST AuthnRequests](https://github.com/perl-net-saml2/perl-Net-SAML2/wiki/_new#implement-functionality-to-post-authnrequests) | Proof of Concept | timlegge |
| testapp | Low | [Customise Index Page Show supported SSO for each IdP](https://github.com/perl-net-saml2/perl-Net-SAML2/wiki/_new#customise-index-page-show-supported-sso-for-each-idp) | Proof of Concept | timlegge |
| testapp | Low | [Session Support](https://github.com/perl-net-saml2/perl-Net-SAML2/wiki/_new#session-support-for-the-testapp) | Initial Review | timlegge |
| Net::SAML2 | Medium | [Secure Code Review](https://github.com/perl-net-saml2/perl-Net-SAML2/wiki/_new#secure-code-review) | | |
| Net::SAML2 | Medium | [SAML2 Specification Compliance](https://github.com/perl-net-saml2/perl-Net-SAML2/wiki/_new#saml2-specification-compliance) | | |

## Implement functionality to POST AuthnRequests 

Net::SAML2 does not support making HTTP-POST requests to the IdP so it cannot support making posting AuthnRequests.  Support should also be added to the testapp to allow testing against real IdPs.

## Customise Index Page Show supported SSO for each IdP

The metadata of the IdP specifies the supported IdP bindings for Single Sign On.  The testapp should show the list of IdPs and a button or other method to initiate a SSO login to each of the supported SSO binding URLs.

## Session support for the testapp

This is to improve the usability of the testapp for testing - The current "logged in" page does not refresh properly and act like a real application.  This should improve that.

## Secure Code Review


## SAML2 Specification Compliance