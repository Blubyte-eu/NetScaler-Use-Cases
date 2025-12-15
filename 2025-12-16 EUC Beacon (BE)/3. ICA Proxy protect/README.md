# Use-Case : Protecting ICA-proxy role

## Description
In order to enhance security of NetScaler Gateway setups, we regularly split the AAA and ICA-Proxy roles on to different instances.
This allows each role to be configured and managed in a more strict way.
The setup would use optimal gateway routing to route traffic to dedicated ICA-Proxy instances.
The following configuration items could be used to further secure the ICA-Proxy role.

## CLI Snippet

Enforce SNI

```
add ssl profile SSL_PROFILE_SNI -tls1 DISABLED -tls11 DISABLED -tls12 ENABLED -tls13 ENABLED -denySSLReneg FRONTEND_CLIENT -HSTS ENABLED -maxage 157680000 -SNIenable ENABLED

bind ssl vserver NS-GW-VIP1 –sslprofile SSL_PROFILE_SNI
bind ssl vserver NS-GW-VIP1 –certkeyname FQDN_SAN_certif –SNICert
```

Turn off authentication and do not link any session policies / profiles / authentication policies

```
set vpn parameter -defaultAuthorizationAction DENY
```

Do not allow HTTP requests to the ICA-Proxy gateway


```
add responder policy RS_POL_Block_HTTP 'true' DROP
bind vpn vserver MY_GW -policy RS_POL_Block_HTTP -priority 1 -gotoPriorityEpression END -type REQUEST
```

Do not allow HTTP requests to the AAA/VPN module by using built-in WAF (Assuming active)


```
set appfw profile ns-vpn-default-appfw-profile -denylist ON
bind appfw profile ns-vpn-default-appfw-profile -denylist TRUE -valueType Expression -ruleAction log RESET
```