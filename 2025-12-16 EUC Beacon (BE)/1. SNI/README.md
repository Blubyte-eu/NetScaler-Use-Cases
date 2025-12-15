# Use-Case : Require TLS SNI

## Description
To whitelist valid traffic, an effective way is to utilize TLS SNI.
During the early TLS Handshake, only requests with a valid SNI extension are allowed

## CLI Snippet

```
add ssl profile SSL_PROFILE_SNI -tls1 DISABLED -tls11 DISABLED -tls12 ENABLED -tls13 ENABLED -denySSLReneg FRONTEND_CLIENT -HSTS ENABLED -maxage 157680000 -SNIenable ENABLED

bind ssl vserver NS-GW-VIP1 –sslprofile SSL_PROFILE_SNI
bind ssl vserver NS-GW-VIP1 –certkeyname FQDN_SAN_certif –SNICert
```

Make sure not to bind a “default certificate”
