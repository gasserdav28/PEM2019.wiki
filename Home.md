# PEM2019 API
The PEM2019 API allows smart devices to communicate with a backend and store as well as retrieve relevant sensor data.

## Getting Started: Register Device
Upon the first bootup, each client will request a unique identity token. This is done via the following request:

`
GET pwp.um.ifi.lmu.de/g17/login
`

## Working with Sensor Data
The client can use the `/sensorData` endpoint store and retrieve data in and from the cloud. 


### API Request: Get Sensor Data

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
          <li>Gas Sensor - id: 1</li>
          <li>XYZ Sensor - id: 2</li>
          <li>XYZ Sensor - id: 3</li>
          <li>XYZ Sensor - id: 4</li>
          <li>XYZ Sensor - id: 5</li>
        </ul>
    </td> 
    <td>number</td>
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
    <td>string</td>
  </tr>
</table>

### Sensor Data Response Body
An example response for the above query could look like this:

```
{
    userId: 7819343,                            # A seven character long sequence
    created: "2019-07-11 00:01:45.039724",      # The time this entry was created
    sensorId: 1,                                # The id of the specific sensor type
    data: { ... }                               # Can be abitrary
}
```