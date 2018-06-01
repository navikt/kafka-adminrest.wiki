# Overview
| __Entity__ | __GET__ | __POST__ | _PUT_ | _DELETE_ |
|------------|---------|----------|-------|----------|
| /acls | get all acls | N/A | N/A | N/A |
| /brokers   | get list of brokers | N/A | N/A | N/A | 
| /brokers/{brokerID} | get broker config | N/A | N/A | N/A |
| /groups | get kafka LDAP groups |  N/A | N/A | N/A |
| /groups/{groupName} | get members | N/A | N/A | N/A | 
| /topics | get all topics | [create new topic](###New-topic) | N/A | N/A |
| /topics/{topicName} | get topic config | N/A | update topic config | delete topic |
| /topics/{topicName}/acls | get topic acls | N/A | N/A | N/A |
| /topics/{topicName}/groups | get topic groups and members | N/A | update groups members | N/A | 


# Authentication
All changes (POST, DELETE, PUT) require basic authentication of valid user (e.g. n145821). Verification against **_production ldap_** since everyone remember their daily login, but maybe not for test and preprod.

Each of the APIs is a link to the corresponding code. Please look into code details for more information.  
# [Topic API](https://github.com/navikt/kafka-adminrest/blob/master/src/main/kotlin/no/nav/integrasjon/api/v1/Topics.kt)
### GET list of topics in kafka cluster - ./api/v1/topics
```
http://localhost:8080/api/v1/topics
```
Result
```json
{
    "testing01": {
        "name": "testing01",
        "internal": false
    },
    "testing07": {
        "name": "testing07",
        "internal": false
    },
    "_schemas": {
        "name": "_schemas",
        "internal": false
    },
    "testing09": {
        "name": "testing09",
        "internal": false
    },
    "__confluent.support.metrics": {
        "name": "__confluent.support.metrics",
        "internal": false
    }
}
```
***
### New topic
Example payload
```json
{"name":"testing03","numPartitions":1}
```
Result
```json
{
    "first": {
        "first": "Topic testing03",
        "second": "Created"
    },
    "second": [
        {
            "groupType": "producer",
            "name": "KAFKA_PRODUCER_testing03",
            "members": [
            ],
            "result": {
                "protocolOpType": 105,
                "responseControls": [
                ],
                "messageID": 2,
                "resultCode": {
                    "intValue": 0,
                    "name": "success",
                    "stringRepresentation": "0 (success)"
                },
                "diagnosticMessage": null,
                "matchedDN": null,
                "referralURLs": [
                ]
            }
        },
        {
            "groupType": "consumer",
            "name": "KAFKA_CONSUMER_testing03",
            "members": [
            ],
            "result": {
                "protocolOpType": 105,
                "responseControls": [
                ],
                "messageID": 3,
                "resultCode": {
                    "intValue": 0,
                    "name": "success",
                    "stringRepresentation": "0 (success)"
                },
                "diagnosticMessage": null,
                "matchedDN": null,
                "referralURLs": [
                ]
            }
        }
    ],
    "third": {
        "first": [
            {
                "resource": {
                    "resourceType": "TOPIC",
                    "name": "testing03"
                },
                "entry": {
                    "data": {
                        "principal": "Group:KAFKA_PRODUCER_testing03",
                        "host": "*",
                        "operation": "WRITE",
                        "permissionType": "ALLOW"
                    }
                }
            },
            {
                "resource": {
                    "resourceType": "TOPIC",
                    "name": "testing03"
                },
                "entry": {
                    "data": {
                        "principal": "Group:KAFKA_PRODUCER_testing03",
                        "host": "*",
                        "operation": "DESCRIBE",
                        "permissionType": "ALLOW"
                    }
                }
            },
            {
                "resource": {
                    "resourceType": "TOPIC",
                    "name": "testing03"
                },
                "entry": {
                    "data": {
                        "principal": "Group:KAFKA_CONSUMER_testing03",
                        "host": "*",
                        "operation": "READ",
                        "permissionType": "ALLOW"
                    }
                }
            },
            {
                "resource": {
                    "resourceType": "TOPIC",
                    "name": "testing03"
                },
                "entry": {
                    "data": {
                        "principal": "Group:KAFKA_CONSUMER_testing03",
                        "host": "*",
                        "operation": "DESCRIBE",
                        "permissionType": "ALLOW"
                    }
                }
            }
        ],
        "second": "Created"
    }
}
```
***
### DELETE a topic - ./api/v1/topcis/{topicName}

No payload required

Result
```json
{
    "first": {
        "first": "Topic testing07",
        "second": "Deleted"
    },
    "second": [
        {
            "groupType": "producer",
            "name": "KAFKA_PRODUCER_testing07",
            "members": [
            ],
            "result": {
                "protocolOpType": 107,
                "responseControls": [
                ],
                "messageID": 2,
                "resultCode": {
                    "intValue": 0,
                    "name": "success",
                    "stringRepresentation": "0 (success)"
                },
                "diagnosticMessage": null,
                "matchedDN": null,
                "referralURLs": [
                ]
            }
        },
        {
            "groupType": "consumer",
            "name": "KAFKA_CONSUMER_testing07",
            "members": [
            ],
            "result": {
                "protocolOpType": 107,
                "responseControls": [
                ],
                "messageID": 3,
                "resultCode": {
                    "intValue": 0,
                    "name": "success",
                    "stringRepresentation": "0 (success)"
                },
                "diagnosticMessage": null,
                "matchedDN": null,
                "referralURLs": [
                ]
            }
        }
    ],
    "third": {
        "first": {
            "resourceFilter": {
                "resourceType": "TOPIC",
                "name": "testing07"
            },
            "entryFilter": {
                "data": {
                    "principal": null,
                    "host": null,
                    "operation": "ANY",
                    "permissionType": "ANY"
                }
            }
        },
        "second": "Deleted"
    }
}
```
***
### GET topic configuration - ./api/v1/topics/{topicName}
```
http://localhost:8080/api/v1/topics/testing01
```
Result
```json
{
    "ConfigResource{type=TOPIC, name='testing01'}": {
        "entries": [
            {
                "name": "compression.type",
                "value": "producer",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "message.format.version",
                "value": "1.0-IV0",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "file.delete.delay.ms",
                "value": "60000",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "leader.replication.throttled.replicas",
                "value": "",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "max.message.bytes",
                "value": "1000012",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "min.compaction.lag.ms",
                "value": "0",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "message.timestamp.type",
                "value": "CreateTime",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "min.insync.replicas",
                "value": "1",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "segment.jitter.ms",
                "value": "0",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "preallocate",
                "value": "false",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "index.interval.bytes",
                "value": "4096",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "min.cleanable.dirty.ratio",
                "value": "0.5",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "unclean.leader.election.enable",
                "value": "false",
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
                "name": "delete.retention.ms",
                "value": "86400000",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "cleanup.policy",
                "value": "delete",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "flush.ms",
                "value": "9223372036854775807",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "follower.replication.throttled.replicas",
                "value": "",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "segment.bytes",
                "value": "1073741824",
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
            },
            {
                "name": "segment.ms",
                "value": "604800000",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "message.timestamp.difference.max.ms",
                "value": "9223372036854775807",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "flush.messages",
                "value": "9223372036854775807",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            },
            {
                "name": "segment.index.bytes",
                "value": "10485760",
                "isDefault": true,
                "isSensitive": false,
                "isReadOnly": false
            }
        ]
    }
}
```
***
### PUT an update of topic configuration - ./api/v1/topics/{topicName}
 
Example payload
```json
{"name": "retention.ms","value": "3600555"}
```

Result
```json
{
    "first": "ConfigEntry(name=retention.ms, value=3600555, isDefault=false, isSensitive=false, isReadOnly=false)",
    "second": "has been updated"
}
```
***
### GET topic access control lists - ./api/v1/topics/{topicName}/acls
```
http://localhost:8080/api/v1/topics/testing01/acls
```
Result
```json
[
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing01"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_PRODUCER_testing01",
                "host": "*",
                "operation": "WRITE",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing01"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_PRODUCER_testing01",
                "host": "*",
                "operation": "DESCRIBE",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing01"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_CONSUMER_testing01",
                "host": "*",
                "operation": "READ",
                "permissionType": "ALLOW"
            }
        }
    },
    {
        "resource": {
            "resourceType": "TOPIC",
            "name": "testing01"
        },
        "entry": {
            "data": {
                "principal": "Group:KAFKA_CONSUMER_testing01",
                "host": "*",
                "operation": "DESCRIBE",
                "permissionType": "ALLOW"
            }
        }
    }
]
```
***
### GET topic groups and members - ./api/v1/topics/{topicName}/groups
```
http://localhost:8080/api/v1/topics/testing01/groups
```
Result
```json
[
    {
        "groupType": "producer",
        "name": "KAFKA_PRODUCER_testing01",
        "members": [
            "uid=srvkafkaproducer,ou=users,dc=security,dc=example,dc=com"
        ],
        "result": {
            "protocolOpType": null,
            "responseControls": [
            ],
            "messageID": 0,
            "resultCode": {
                "intValue": 0,
                "name": "success",
                "stringRepresentation": "0 (success)"
            },
            "diagnosticMessage": null,
            "matchedDN": null,
            "referralURLs": [
            ]
        }
    },
    {
        "groupType": "consumer",
        "name": "KAFKA_CONSUMER_testing01",
        "members": [
        ],
        "result": {
            "protocolOpType": null,
            "responseControls": [
            ],
            "messageID": 0,
            "resultCode": {
                "intValue": 0,
                "name": "success",
                "stringRepresentation": "0 (success)"
            },
            "diagnosticMessage": null,
            "matchedDN": null,
            "referralURLs": [
            ]
        }
    }
]
```
***
### PUT an update of groups membership - ./api/v1/topics/{topicName}/groups

Example payload
```json
{"role": "producer","operation": "remove","member":"srvkafkaproducer2"}

role: producer|consumer
operation: add|remove
```
Result
```json
{
    "protocolOpType": 103,
    "responseControls": [
    ],
    "messageID": 3,
    "resultCode": {
        "intValue": 0,
        "name": "success",
        "stringRepresentation": "0 (success)"
    },
    "diagnosticMessage": null,
    "matchedDN": null,
    "referralURLs": [
    ]
}
```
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