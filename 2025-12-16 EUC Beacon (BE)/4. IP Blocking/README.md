# Use-Case : IP Blocking

## Description
Implement Geo-IP blocking based on countries or block IP addresses that have a known bad reputation.

## CLI Snippet

Geo IP Blocking
```
add policy expression EXP_BLACKLIST_COUNTRIES "CLIENT.IP.SRC.MATCHES_LOCATION(\"*.BY.*.*.*.*\") || CLIENT.IP.SRC.MATCHES_LOCATION(\"*.IR.*.*.*.*\") || CLIENT.IP.SRC.MATCHES_LOCATION(\"*.RU.*.*.*.*\") || CLIENT.IP.SRC.MATCHES_LOCATION(\"*.UA.*.*.*.*\")"
add audit messageaction AU_ACT_BLACKLIST_COUNTRIES ALERT "\"log=Dropped_connection geo=\" + CLIENT.IP.SRC.LOCATION(2) + \" source.ip=\" + CLIENT.IP.SRC"
add responder policy RS_POL_BLACKLIST_COUNTRIES EXP_BLACKLIST_COUNTRIES DROP DROP -logAction AU_ACT_BLACKLIST_COUNTRIES
bind responder global RS_POL_BLACKLIST_COUNTRIES 2 END -type OTHERTCP_REQ_OVERRIDE
bind vpn vserver GATEWAY -policy RS_POL_BLACKLIST_COUNTRIES -priority 1 -gotoPriorityExpression END -type REQUEST

set locationparameter –matchWildcardtoany YES

```

IP Reputation

```
enable feature reputation
set reputation settings –proxyserver %proxyserver% -proxyPort 8080

add responder policy RESP_BLOCK_MAL_IPS "CLIENT.IP.SRC.IPREP_IS_MALICIOUS" DROP
bind responder global RESP_BLOCK_MAL_IPS 1 -type OTHERTCP_REQ_OVERRIDE
```