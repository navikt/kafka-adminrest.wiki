# Overview

## Prefix
The list of entities below must be prefixed with https://host:port/api/v1/entity

## List of endpoints
| __Entity__ | __GET__ | __POST__ | _PUT_ | _DELETE_ |
|------------|---------|----------|-------|----------|
| /acls | [get all acls](#get-acess-control-lists) | N/A | N/A | N/A |
| /brokers   | [get brokers](#get-brokers) | N/A | N/A | N/A | 
| /brokers/{brokerID} | [get broker config](#get-broker-configuration) | N/A | N/A | N/A |
| /groups | [get kafka LDAP groups](#get-kafka-groups) |  N/A | N/A | N/A |
| /groups/{groupName} | [get members](#get-group-members) | N/A | N/A | N/A | 
| /topics | [get all topics](#get-topics) | [create new topic](#new-topic) | N/A | N/A |
| /topics/{topicName} | [get topic config](#get-topic-configuration) | N/A | [update topic config](#update-topic-configuration) | [delete topic](#delete-topic) |
| /topics/{topicName}/acls | [get topic acls](#get-topic-access-control-lists) | N/A | N/A | N/A |
| /topics/{topicName}/groups | [get topic groups and members](#get-topic-groups-and-members) | N/A | [update group members](#update-group-membership) | N/A | 


# Authentication
All changes (POST, DELETE, PUT) require basic authentication of valid user (e.g. n145821 or srvsomething). Verification against **_production ldap_** since everyone remember their daily login, but maybe not for test and preprod.

Each of the APIs is a link to the corresponding code. Please look into code details for more information.  
# [Topic API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Topics.kt)

### Get topics
Returns a map of topics 
***

### New topic
JSON payload with topic name and number of partitions (normally 3).
```json
{"name":"testing03","numPartitions":3}
```
The following will be created
1. The new topic 'name' with 'numPartitions' and replica factor inherited from the default replica factor setting in broker configuration
2. A couple of LDAP groups, one producer - and one consumer group
3. A set of access control lists for the topic. The producer group gets DESCRIBE and WRITE access, while the consumer group gets DESCRIBE and READ.

_*Observation*_ - due to restrictions in length of group name i Active Directory (CN length <= 64), topic name length <= 61.  
***

### Delete topic
No payload required and all events in topic will be deleted. There is no point of return from this operation.

The following will be deleted
1. The set of access control lists for the topic
2. The producer - and consumer groups in LDAP
3. The topic itself

***
### Get topic configuration
Returns a list configuration entries. 
***

### Update topic configuration
 
JSON payload with name of the configuration entry and new value. Please see 'get topic configuration' and code in order to sort out which entries are white listed for update. 
```json
{"name": "retention.ms","value": "3600555"}
```

See [ATOM's kafka page](https://confluence.adeo.no/display/ATOM/Kafka) for changing a topic configuration to compact log with infinite retention.
***

### Get topic access control lists
Returns a list of access control list for the topic
***

### Get topic groups and members
Returns the producer - and consumer group with their members
***

### Update group membership

JSON payload with role, membership operation and member in matter
```json
{"role": "producer","operation": "remove","member":"srvkafkaproducer2"}

role: producer|consumer
operation: add|remove
member: service user to be added/removed
```
***

# [Broker API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Brokers.kt) 

### Get brokers
Returns a list of kafka brokers
***
### Get broker configuration
Returns a list of configuration entries

# [Access Control List API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/AccessControlList.kt)

### Get Acess Control Lists
Returns a list of access control lists for all resources in kafka cluster

# [Group API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Groups.kt)

### Get kafka groups
Returns a list of LDAP producer - and consumer groups
***

### Get group members
Returns a list of group members