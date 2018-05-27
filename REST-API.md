# Broker API

GET list of brokers in kafka cluster - ./api/v1/brokers

```
http://localhost:8080/api/v1/brokers
```
Result
```json
[{"id":0,"idString":"0","host":"localhost","port":9092,"rack":null}]
```

GET configuration for a broker - ./api/v1/brokers/{brokerID}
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
# Access Control List API

GET all ACLs in kafka cluster - ./api/v1/acls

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