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
    <td>addresses/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>addresses/{uuid}/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>addresses/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>addresses/{uuid}/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>addresses/{uuid}/</td>
    <td>204</td>
    <td>404</td>
  </tr>
</table>


## Auth

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>PUT</td>
    <td>auth/{user_id}/change-password/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>auth/login/</td>
    <td>200</td>
    <td>401</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>auth/login-mobile/</td>
    <td>200</td>
    <td>401</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>auth/logout/</td>
    <td>201</td>
    <td>403</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>auth/social-login/{provider}/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>auth/token/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>auth/token/refresh/</td>
    <td>200</td>
    <td>404</td>
  </tr>
</table>


## Check Ticket

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>PUT</td>
    <td>check-ticket/events/{event_uuid}/</td>
    <td>200</td>
    <td>400</td>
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
    <td>events/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>events/{uuid}/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>events/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>events/{uuid}/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>events/{uuid}/</td>
    <td>204</td>
    <td>400</td>
  </tr>
</table>

## Tickets

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>events/{event_uuid}/tickets/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>events/{event_uuid}/tickets/{uuid}/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>events/{event_uuid}/tickets/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>events/{event_uuid}/tickets/{uuid}/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>events/{event_uuid}/tickets/{uuid}/</td>
    <td>204</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>events/{event_uuid}/tickets/{uuid}/send-ticket-email/</td>
    <td>200</td>
    <td>400</td>
  </tr>
</table>


## CartPayment

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>payments/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>payments/{uuid}/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>payments/</td>
    <td>201</td>
    <td>400</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>payments/{uuid}/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>payments/{uuid}/</td>
    <td>204</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>payments/generate_invoice/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>payments/generate_invoice/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>payments/{payment_uuid}/history/</td>
    <td>200</td>
    <td>400</td>
  </tr>
</table>


## Users

<table>
  <tr>
    <th>Método HTTP</th>
    <th>API Endpoint</th>
    <th>HTTP Status OK</th>
    <th>HTTP Status ERROR</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>users/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>users/{uuid}/</td>
    <td>200</td>
    <td>404</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>users/{uuid}/</td>
    <td>200</td>
    <td>400</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>users/</td>
    <td>201</td>
    <td>400</td>
 </tr>
 <tr>
    <td>DELETE</td>
    <td>users/</td>
    <td>204</td>
    <td>400</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>users/history/</td>
    <td>200</td>
    <td>400</td>
  </tr>
 </table>