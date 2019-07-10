# PEM2019 API
The PEM2019 API allows smart devices to communicate with a backend and store as well as retrieve relevant sensor data.

## Getting Started: Register Device
Upon the first bootup, each client will request a unique identity token. This is done via the following request:

`
GET pwp.um.ifi.lmu.de/g17/login
`

## Working with Sensor Data
The client can use the `/sensorData` endpoint store and retrieve data in and from the cloud. 


### API Request
To retrieve data from the cloud the client has to specify certain query parameters.
The response isn't currently limited in time so the client bears the risk of query too much data.
Instead, the client should specify a tight timespan using the `from` and `to` query parameters.

`
GET pwp.um.ifi.lmu.de/g17/sensorData?sensorId=<sensor_id>&from=<start_timestamp>&to=<end_timestamp>&userId=<user_id>
`

### Query Parameters

<table style="width:100%">
  <tr>
    <th>Query</th>
    <th>Description </th> 
    <th>Type</th>
  </tr>
  <tr>
    <td>sensorId</td>
    <td>
      Each sensor type has a predefined id. The current list of the supported sensor ids are:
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