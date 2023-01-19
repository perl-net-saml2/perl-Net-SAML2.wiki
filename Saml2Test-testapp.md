# Introduction

The [git repository](https://github.com/perl-net-saml2) for Perl's Net::SAML2 cpan module includes a test application that implements a SAML2 Service Provider that is used to test Net::SAML2 against multiple Identity Providers (IdPs).

Over the last few releases the testapp has been improved to make it easier to test Net::SAML2 against multiple IdPs. Adding a new IdP is simple:

# Adding a new IdP to the testapp

1. Add a new directory to the xt/testapp/IdPs directory (the name of the IdP ex. shibboleth)
1. Copy the IdP's metadata to the new directory (ex. xt/testapp/IdPs/shibboleth/metadata.xml
1. Copy the IdP's cacert to the new directory (ex. xt/testapp/IdPs/shibboleth/cacert.pem
1. Create an IdP's attribute mapping config if needed (ex. xt/testapp/IdPs/shibboleth/mappings.yml)
1. The new IdP configuration will automatically show up on the index page of the testapp.

# Initiating an Authentication Request

Simply clicking on the link for an IdP performs a SAML2 HTTP-Redirect to the IdP to allow you to log on.

![Screenshot from 2023-01-16 22-42-43](https://user-images.githubusercontent.com/1029883/213033764-4bcd0aec-356d-4b3a-ae7f-3f50336d9fd8.png)

After you successfully log on, the IdP initiates a SAML2 callback to the testapp application which processes the SAML2 assertion and displays the user attributes.

Currently the testapp only supports a HTTP-Redirect to initiate a login request but there are plans to support other Binding methods.

The testapp supports multiple binding types as a response including:

1. HTTP-POST
1. SOAP

The logged in page displays a dynamic message specifying the Login Method: "Successful Login via POST" to tell you how the IdP communicated to the testapp Service Provider.

# Initiating a LogoutRequest

Many IdPs have different supported Bindings for a LogoutRequest.  The logged in page dynamically displays the supported Logout options for each IdP.

![User Logged in Page](https://user-images.githubusercontent.com/1029883/213034494-d9f83bdd-df96-4f9a-a0c1-412986764fa4.png)

Upon Logout, the index page displays a dynamic message that specifies the Logout method: "Successful logout via: SOAP".

![Successful Logout](https://user-images.githubusercontent.com/1029883/213038157-4d70d44b-8ae1-44b6-8f77-d6fba546c9cf.png)

# Testing with testapp 

Currently testapp has been used to test against the following IdPs:

1. Auth0 (requires Net::SAML2 >=0.39)
1. Azure (Microsoft Office 365)
1. GSuite (Google)
1. Jump
1. Keycloak
1. Okta
1. OneLogin
1. PingIdentity (requires Net::SAML2 >=0.54)
1. samltest
1. shibboleth

If you are testing against multiple IdPs it is a good idea to configure them to test different Binding/Response methods.  A number of the listed providers above only support POST responses.  However, Keycloak and Shibboleth also support SOAP and SOAP-Artifact.