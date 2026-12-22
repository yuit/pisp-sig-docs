# tppAccountsRequest (/tppAccountsRequest)

> The **/tppAccountsRequest** resource is used to request consent from a user for access to their accounts information. This resource must be called before the /tppAccounts resource can be queried which provides the account information.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `POST /tppAccountsRequest` | **PISP** | **DFSP** | Request access from the user to distribute account information from the user DFSP to the PISP. | `PUT /tppAccountsRequest/{ID}` or `PUT /tppAccountsRequest/{ID}/error` |
| `PUT /tppAccountsRequest/{ID}` | **DFSP** | **PISP** | Return the current state of the permissions relating to a particular authorization request. | — |
| `PUT /tppAccountsRequest/{ID}/error` | **DFSP** | **PISP** | Inform the caller if the server is unable to complete the accounts consent request or a processing error occurs. | — |

---

## API Reference

### Requests

#### `POST /tppAccountsRequest`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppAccountsRequest/{ID}` | `PUT /tppAccountsRequest/{ID}/error` |

The `POST /tppAccountsRequest` is used to request access from the user to distribute account information from the user DFSP to the PISP.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **accountRequestId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the account consent request object. The ID should be reused for resends of the same consent request. A new ID should be generated for each new account consent request. |
| **partyIdInfo** | 1 | [PartyIdInfo](#428-partyidinfo) | The identifier of the customer on behalf of whom the consent request is being made. |
| **authChannels** | 1..n | [ConsentRequestChannelType](#413-consentrequestchanneltype) | A collection of the types of authentication that the DFSP may use to verify that its customer has in fact requested access for the PISP to the accounts requested. |
| **callbackUri** | 0..1 | [Uri](#438-uri) | The callback URI that the user will be redirected to after completing verification via the WEB authorization channel |

---

### Callbacks

#### `PUT /tppAccountsRequest/{ID}`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

When a PISP requests a series of permissions from a DFSP on behalf of a DFSP's customer, not all the permissions requested may be granted by the DFSP. Conversely, the out-of-loop authorization process may result in additional privileges being granted by the account holder to the PISP. The `PUT /tppAccountsRequest/{ID}` resource returns the current state of the permissions relating to a particular authorization request. The data model for this call is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **authChannels** | 1 | [ConsentRequestChannelType](#413-consentrequestchanneltype) | The authorization channel chosen by the DFSP from the list of supported authorization channels proposed by the PISP in the original request. |
| **callbackUri** | 0..1 | [Uri](#438-uri) | The callback URI that the user will be redirected to after completing verification via the WEB authorization channel |
| **authUri** | 0..1 | [Uri](#438-uri) | The URI that the PISP should call to complete the linking procedure if completion is required. |
| **authToken** | 0..1 | [BinaryString](#410-binarystring) | The bearer token given to the PISP by the DFSP as part of the out-of-loop authentication process |

---

#### `PUT /tppAccountsRequest/{ID}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

This section describes the error callbacks that are used by the server under the resource **/tppAccountsRequest**.

If the server is unable to complete the accounts consent request, or if an out-of-loop processing error or another processing error occurs, the error callback `PUT /tppAccountsRequest/{ID}/error` is used. The {ID} in the URI should contain the {ID} that was used in the `POST /tppAccountsRequest` request. The data model for this resource is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#419-errorinformation) | Error code, category description. |
