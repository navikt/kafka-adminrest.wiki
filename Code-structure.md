## [Function main](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/Main.kt)

Verification of parameters required by the application, then start ktor with netty, triggering the module kafkaAdminRest.

## [Module kafkaAdminRest](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/KtorServer.kt)

Start up a set of features for ktor and finally the set of available routes (REST interfaces). 

## [Package /api/v1](https://github.com/navikt/kafka-adminrest/tree/master/src/main/kotlin/no/nav/integrasjon/api/v1)

Hosting the different Broker API, ACL API and so on 

## [Package /ldap](https://github.com/navikt/kafka-adminrest/tree/master/src/main/kotlin/no/nav/integrasjon/ldap)

Hosting the LDAP classes LDAPAuthentication (when POST/PUT/DELETE) and LDAPGroup (ldap group management). Both are based on LDAPBase (ldap endpoint connection management)