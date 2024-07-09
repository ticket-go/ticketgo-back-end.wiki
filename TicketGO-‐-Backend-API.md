## Events

<table>
  <tr>
   <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/addresses/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/addresses/{uuid}</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>api/addresses/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/addresses/{uuid}</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>api/addresses/{uuid}</td>
    <td>204</td>
    <td>404</td>
  </tr>
</table>
