With Version > 3.6 Cryptopus supports Single-Sign-On (SSO) with OpenID Connect / Keycloak

## General integration

Cryptopus expects an ID-Token containing a claim named `cryptops_pk_secret_base` with a 32 characters longs alphanumeric secret for each user.  

## Setup with Keycloak

Check [Keycloak Development Setup](https://github.com/puzzle/cryptopus/tree/master/config/docker/keycloak-development) for a working example using Keycloak.

This Setup with Keycloak is based on [RandomString OIDC Mapper](https://github.com/puzzle/keycloak-randomstring-oidc-mapper-extension).

### Create a custom openid connect attribute

![Mainpage](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/keycloak1.png)

* Token Claim Name: cryptopus_pk_secret_base
* User Attribute Name for random string: cryptopus.pk_secret_base

### Cryptopus Auth Config

override existing config/auth.yml:

```
provider: openid-connect

oidc:
  client_id: cryptopus
  host: my-keycloak
  host_port: 443
  host_scheme: https
  secret: 'my-oidc-secret'
  authorization_endpoint: '/auth/realms/my-realm/protocol/openid-connect/auth'
  token_endpoint: '/auth/realms/my-realm/protocol/openid-connect/token'
  user_subject: preferred_username
  certs_url: https://my-keycloak/auth/realms/my-realm/protocol/openid-connect/certs
  additional_scopes:
    - email
```

## Further Resources

* [OpenID Connect Gem](https://github.com/nov/openid_connect) / [Wiki](https://github.com/nov/openid_connect/wiki)
* [OpenID Connect Gem Example App](https://github.com/nov/openid_connect_sample_rp)
* [Keycloak Techlab Puzzle](https://github.com/puzzle/keycloak-techlab)



