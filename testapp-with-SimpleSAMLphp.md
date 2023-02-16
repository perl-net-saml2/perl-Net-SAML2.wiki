# Running SimpleSAMLphp

## Initial Run

`docker run -p 9080:8080 -p 9443:8443 -e SIMPLESAMLPHP_SP_ENTITY_ID=saml-poc -e SIMPLESAMLPHP_SP_ASSERTION_CONSUMER_SERVICE=http://localhost:4300/login/callback -d kristophjunge/test-saml-idp`

## Convert testapp metadata.xml

1. Connect to https://netsaml2-testapp.local and download the metadata.xml
2. Connect to https://localhost:9443/simplesaml/admin/metadata-converter.php?
3. Login with username _admin_ and password _secret_.
4. Either copy the metadata content into the field or select the file and click *parse*
5. Copy the output to a file until needed


This allows you to get the docker container downloaded and access some of the 
The easiest method is to use a docker-compose file to run a docker version.  I used the existing https://github.com/kristophjunge/docker-test-saml-idp but my own simple docker-compose.yml:

`version: '3'`

`services:`

  `opensaml:`
    `image: kristophjunge/test-saml-idp`
    `restart: always`
    `ports:`
      `- "9080:8080"`
      `- "9443:8443"`
    `volumes:`
      `- ./config/authsources.php:/var/www/simplesamlphp/config/authsources.php:z`
      `- ./config/saml20-sp-remote.php:/var/www/simplesamlphp/metadata/saml20-sp-remote.php:z`


