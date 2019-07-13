# PEM2019 API
The PEM2019 API allows smart devices to communicate with a backend and store as well as retrieve relevant sensor data.

## Getting Started: Register Device
Upon the first bootup, each client will request a unique identity token. This is done via the following request:

`
GET https://pwp.um.ifi.lmu.de/g17/registerDevice
`

## Working with Sensor Data
The client can use the `/sensorData` endpoint store and retrieve data. 

### API Request: Send Sensor Data
`
POST https://pwp.um.ifi.lmu.de/g17/sensorData
`
#### Sensor Data Request Body
An example request body could look like this:

```
[{
    "userId": "7819343",                            # A seven character long sequence
    "timestamp": "2019-07-11 00:01:45.039724",      # The time this data was created
    "sensorId": "1",                                # The id of the specific sensor type
    "data": {
       "value": 0.0002                              # value = name of value, eg "temperature"
    }                                 
},
{...}]
```

### API Request: Get Sensor Data

Get all SensorIds: 

```
GET pwp.um.ifi.lmu.de/g17/sensorData/sensorIds
```

`
GET pwp.um.ifi.lmu.de/g17/sensorData?sensorId=<sensor_id>&from=<start_timestamp>&to=<end_timestamp>&userId=<user_id>
`

To retrieve data from the cloud the client has to specify certain query parameters.
The client should specify a timespan using the `from` and `to` query parameters.

> The response isn't currently limited in time so the client is responsible to limit the response data.


### Request Query Parameters Schema

<table style="width:100%">
  <tr>
    <th>Query</th>
    <th>Description </th> 
    <th>Type</th>
  </tr>
  <tr>
    <td>sensorId</td>
    <td>
        Each sensor type has a predefined id. The `sensorIds` endpoint also returns a list of currently supported sensor 
        ids. The current list of the supported sensor ids are:
        <ul>
          <li>Bewegungssensor - id: 1</li>
          <li>Geraeuschsensor - id: 2</li>
          <li>Temperatur, Luftfeuchtigkeit Sensor - id: 3</li>
          <li>eCO2 TVOC SGP30 Sensor - id: 4</li>
          <li>Licht Sensor - id: 5</li>
          <li>Button 1 - id: 6</li>
          <li>Button 2 - id: 7</li>
        </ul>
    </td> 
    <td>String</td>
  </tr>
  <tr>
    <td>from</td>
    <td>The start timestamp of the query result</td> 
    <td>Timestamp</td>
  </tr>
  <tr>
    <td>to</td>
    <td>The end timestamp of the query result</td> 
    <td>Timestamp</td>
  </tr>
  <tr>
    <td>userId</td>
    <td>The user identity token that was assigned to the device when it first boot up.</td> 
    <td>number</td>
  </tr>
</table>

### Sensor Data Response Body
An example response for the above query could look like this:

> Note: the response will be an array of sensor readings.

```
[
  {
    userId: "7819343",                            # A seven character long sequence
    timestamp: "2019-07-11 00:01:45.039724",      # The time this entry was created
    sensorId: "1",                                # The id of the specific sensor type
    data: { ... }                                 # Can be abitrary
  },
  {
    userId: "7819343",                            # A seven character long sequence
    timestamp: "2019-07-12 13:01:45.039724",      # The time this entry was created
    sensorId: "1",                                # The id of the specific sensor type
    data: { ... }                                 # Can be abitrary
  }
]
```



## Add User Data (WIP - Soon to come)

```
POST pwp.um.ifi.lmu.de/g17/userdata
```

Current User Data Schema
```
{
    userId: {
        type: number,
        unique: true
    },
    gender: String
}
```

## Monitor Sleep Quality (WIP - Soon to come)

```
POST pwp.um.ifi.lmu.de/g17/sleepQuality
```

### Request Sleep Quality Schema
<table>
  <tr>
    <th>Field Name</th>
    <th>Description </th> 
    <th>Type</th>
  </tr>
  <tr>
    <td>value</td>
    <td>Some Value</td> 
    <td>Some Type</td>
  </tr>
  <tr>
    <td>userID</td>
    <td>The id of the client.</td> 
    <td>number</td>
  </tr>
</table>


## Login

```
POST pwp.um.ifi.lmu.de/g17/login
```

### Request Login Schema
<table>
  <tr>
    <th>Field Name</th>
    <th>Description </th> 
    <th>Type</th>
  </tr>
  <tr>
    <td>userID</td>
    <td>The id of the client.</td> 
    <td>number</td>
  </tr>
</table>

### Response Body

Success Code `200`.
```
{
  success: true,
  message: 'Authentication successful!',
  token: token
}
```

Failure Code 403
```
{
  error: 'UserID not found | UserID empty'
}
```