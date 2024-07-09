## Address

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
    <td>api/events/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/events/{uuid}</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>api/events/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/events/{uuid}</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>api/events/{uuid}</td>
    <td>204</td>
    <td>400</td>
  </tr>
</table>

## Events - Tickets

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/events/{event_uuid}/tickets</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/events/{event_uuid}/tickets/{uuid}</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>api/events/{event_uuid}/tickets</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/events/{event_uuid}/tickets/{uuid}</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>api/events/{event_uuid}/tickets/{uuid}</td>
    <td>204</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/events/{event_uuid}/tickets/{uuid}/verify</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/events/{event_uuid}/tickets/{uuid}/send-ticket-email/</td>
    <td>200</td>
    <td>400</td>
  </tr>
</table>

## Organizations

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/organizations/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/organizations/{uuid}</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>api/organizations/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/organizations/{uuid}</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>api/organizations/{uuid}</td>
    <td>204</td>
    <td>400</td>
  </tr>
</table>

## Payments

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/payments/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/payments/{uuid}</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>api/payments/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/payments/{uuid}</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>api/payments/{uuid}</td>
    <td>204</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>api/payments/generate_invoice</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>api/payments/generate_invoice</td>
    <td>200</td>
    <td>400</td>
  </tr>
</table>