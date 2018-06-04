# Overview
## Prefix
The list of endpoints below must be prefixed with https://host:port/api/v1/entity
## List of endpoints
| __Entity__ | __GET__ | __POST__ | _PUT_ | _DELETE_ |
|------------|---------|----------|-------|----------|
| /acls | get all acls | N/A | N/A | N/A |
| /brokers   | get list of brokers | N/A | N/A | N/A | 
| /brokers/{brokerID} | get broker config | N/A | N/A | N/A |
| /groups | get kafka LDAP groups |  N/A | N/A | N/A |
| /groups/{groupName} | get members | N/A | N/A | N/A | 
| /topics | [get all topics](#get-topics) | [create new topic](#new-topic) | N/A | N/A |
| /topics/{topicName} | [get topic config](#get-topic-configuration) | N/A | [update topic config](#update-topic-configuration) | [delete topic](#delete-topic) |
| /topics/{topicName}/acls | [get topic acls](#get-topic-access-control-lists) | N/A | N/A | N/A |
| /topics/{topicName}/groups | [get topic groups and members](#get-topic-groups-and-members) | N/A | [update group members](#update-group-membership) | N/A | 


# Authentication
All changes (POST, DELETE, PUT) require basic authentication of valid user (e.g. n145821). Verification against **_production ldap_** since everyone remember their daily login, but maybe not for test and preprod.

Each of the APIs is a link to the corresponding code. Please look into code details for more information.  
# [Topic API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Topics.kt)
### Get topics
Result is a map of topics 
***
### New topic
JSON payload with topic name and number of partitions (normally 3).
```json
{"name":"testing03","numPartitions":3}
```
The following will be created
1. The new topic ´name´ with ´numPartitions´ and replica factor inherited from the default replica factor setting in broker configuration
2. A couple of LDAP groups, one producer - and one consumer group
3. A set of access control lists for the topic. The producer group gets DESCRIBE and WRITE access, while the consumer group gets DESCRIBE and READ.
***
### Delete topic

No payload required and all events in topic will be deleted. There is no point of return from this operation.

The following will be deleted
1. The set of access control lists for the topic
2. The producer - and consumer groups in LDAP
3. The topic itself

***
### Get topic configuration
Result is a long list of details. See code for which of these can be updated via REST API. 
```json
{
    "ConfigResource{type=TOPIC, name='testing01'}": {
        "entries": [
            {
                "name": "max.message.bytes",
                "value": "1000012",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "retention.bytes",
                "value": "-1",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "retention.ms",
                "value": "3600555",
                "isDefault": false,
                "isSensitive": false,
                "isReadOnly": false
            }
        ]
    }
}
```
***
### Update topic configuration
 
JSON payload with name of the configuration entry and new value.
```json
{"name": "retention.ms","value": "3600555"}
```
Result TBD
***
### Get topic access control lists
Result TBD
***
### Get topic groups and members
Result
*** TBD
### Update group membership

JSON payload with role, membership operation and the service user as member.
```json
{"role": "producer","operation": "remove","member":"srvkafkaproducer2"}

role: producer|consumer
operation: add|remove
```
Result TBD
# [Broker API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Brokers.kt) 
### GET list of brokers in kafka cluster - ./api/v1/brokers
```
http://localhost:8080/api/v1/brokers
```
Result
```json
[{"id":0,"idString":"0","host":"localhost","port":9092,"rack":null}]
```
***
### GET configuration for a broker - ./api/v1/brokers/{brokerID}
```
http://localhost:8080/api/v1/brokers/0
```
Result (shortened)
```json
{
    "ConfigResource{type=BROKER, name='0'}": {
        "entries": [
            {
                "name": "advertised.host.name",
                "value": null,
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": true
            },
            {
                "name": "log.cleaner.min.compaction.lag.ms",
                "value": "0",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": true
            },
            {
                "name": "leader.imbalance.per.broker.percentage",
                "value": "10",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": true
            }
        ]
    }
}
```
# [Access Control List API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/AccessControlList.kt)
### GET ACLs in kafka cluster - ./api/v1/acls
```
http://localhost:8080/api/v1/acls
```
Result
```json
[
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing09"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_PRODUCER_testing09",
                "host": "*",
                "operation": "WRITE",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing09"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_PRODUCER_testing09",
                "host": "*",
                "operation": "DESCRIBE",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing09"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_CONSUMER_testing09",
                "host": "*",
                "operation": "READ",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing09"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_CONSUMER_testing09",
                "host": "*",
                "operation": "DESCRIBE",
                "permissionType": "ALLOW"
            }
        }
    }
]
```
# [Group API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Groups.kt)
### GET kafka groups - ./api/v1/groups
```
http://localhost:8080/api/v1/groups
```
Result
```json
[
    "KAFKA_CONSUMER_testing07",
    "KAFKA_CONSUMER_testing09",
    "KAFKA_CONSUMER_testing01",
    "KAFKA_PRODUCER_testing01",
    "KAFKA_PRODUCER_testing07",
    "KAFKA_PRODUCER_testing09"
]
```
***
### GET kafka group members - ./api/v1/groups/{groupName}
```
http://localhost:8080/api/v1/groups/KAFKA_CONSUMER_testing09
```
Result
```json
[
    "uid=srvkafkaconsumer,ou=users,dc=security,dc=example,dc=com",
    "uid=srvkafkaconsumer3,ou=users,dc=security,dc=example,dc=com"
]
```