Control of Diago Leader is done through a REST API. Data is sent and received as JSON. Currently, the following operations are supported:

### Register a New User
```
POST /api/user
```
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| Username   | string       | body | The desired username |
| Password   | string       | body | The desired password |

#### Response
```
{
    "payload": {
        "token": "some_token"
    },
    "success": true
}
```

### Login
```
POST /api/login
```
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| Username   | string       | body | The username of the user |
| Password   | string       | body | The password of the user |

#### Response
```
{
    "payload": {
        "token": "some_token"
    },
    "success": true
}
```

### Authorization
All following requests must contain an `Authorization` header, with the value being a token received from either the register or login endpoints above. 

### Create a Test Template
```
POST /api/tests
```

Parameters
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| Name   | string           | body | The name of the test template |
| Jobs   | array of objects | body | The list of jobs associated with this test |
| Chaos  | array of objects | body | The list of simulated disasters for this test |

A Job object has the following parameters:

| Name       | Type   | Description     |
| :--------- | :----- | :--- |
| Name       | string | The name of the job |
| Group      | string | The name of the worker group to which the job should be assigned |
| Priority   | int    | The priority of the job |
| Frequency  | int    | The number of requests per second |
| Duration   | int    | The duration of the job, in seconds |
| HTTPMethod | string | The http method of the request |
| HTTPUrl    | string | The url to which the requests are sent |

A Chaos object has the following parameters:
| Name      | Type   | Description     |
| :-------- | :----- | :--- |
| Namespace | string | The k8s namespace from which to delete pods |
| Selectors | object | Pods marked for deletion must match these label selectors |
| Timeout   | int    | Pods are deleted after this amount of time, in seconds |
| Count     | int    | The number of pods to delete |

Code sample
```
curl "<diago_address>/api/tests"\
  -H "Content-Type: application/json"\
  -d "{
    \"Name\": \"Test1\",
    \"Jobs\": [
      {
        \"Name\": \"alpha\",
        \"Group\": \"test-worker\",
        \"Priority\": 0,
        \"Frequency\": 50,
	\"Duration\": 300,
	\"HTTPMethod\": \"GET\",
	\"HTTPUrl\": \"http://dummy-service.default.svc.cluster.local:8080\"
      }
    ],
    \"Chaos\": [
      {
        \"Namespace\": \"default\",
        \"Selectors\": {
          \"app\": \"dummy\"
        },
        \"Timeout\":  20,
	\"Count\":   2
      }
    ]
  }"
```

### List Test Templates
```
GET /api/tests
```

Parameters
| Name   | Type             | In    | Description     |
| :----- | :--------------- | :----  | :-- |
| prefix | string           | query | The prefix of the test template ids |

### Get a Test Template
```
GET /api/tests/{testid}
```

Parameters
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| testid | string           | path | The id of the test template |

### Delete a Test Template
```
DELETE /api/tests/{testid}
```

Parameters
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| testid | string           | path | The id of the test template |

### Start an Adhoc Test
```
POST /api/tests/{testid}/start
```

Parameters
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| testid | string           | path | The id of the test template |

### Stop an Ongoing Test
```
POST /api/tests/{testid}/stop
```

Parameters
| Name   | Type             | In   | Description     |
| :----- | :--------------- | :--- | :-- |
| testid | string           | path | The id of the test template |

### List Test Instances
```
GET /api/test-instances
```

Parameters
| Name   | Type             | In    | Description     |
| :----- | :--------------- | :---  | :-- |
| testid | string           | query | The id of the test template for which test instances were run |

### Create a Test Schedule
```
POST /api/test-schedules
```

Parameters
| Name     | Type             | In   | Description     |
| :------- | :--------------- | :--- | :-- |
| Name     | string           | body | The name of the test schedule |
| TestID   | string           | body | The id of the test template to run on schedule |
| CronSpec | string           | body | A crontab to specify the schedule to follow |

Code sample
```
curl "<diago_address>/api/test-schedules"\
  -H "Content-Type: application/json"\
  -d "{
    \"Name\": \"TestSchedule1\",
    \"TestID\": \"Test1\",
    \"CronSpec\": \"* * * * *\"
  }"
```

### List Test Schedules
```
GET /api/test-schedules
```

Parameters
| Name   | Type             | In    | Description     |
| :----- | :--------------- | :---  | :-- |
| testid | string           | query | The id of the test template scheduled |

### Delete a Test Schedule
```
DELETE /api/test-schedules/{scheduleid}
```

Parameters
| Name       | Type             | In    | Description     |
| :-----     | :--------------- | :---  | :-- |
| scheduleid | string           | path | The id of the test schedule |