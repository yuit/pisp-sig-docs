# tppConsentRequests (/tppConsentRequests)

> The **/tppConsentRequests** resource is used by a PISP to initiate the process of linking with a DFSP's account on behalf of a user. The PISP contacts the DFSP and sends a list of the permissions that it wants to obtain and the accounts for which it wants permission.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppConsentRequests/{ID}` | **PISP** | **DFSP** | Get information about a previously requested consent. | `PUT /tppConsentRequests/{ID}` or `PUT /tppConsentRequests/{ID}/error` |
| `POST /tppConsentRequests` | **PISP** | **DFSP** | Request a DFSP to grant access to one or more accounts owned by a customer of the DFSP. | `PUT /tppConsentRequests/{ID}` or `PUT /tppConsentRequests/{ID}/error` |
| `PATCH /tppConsentRequests/{ID}` | **DFSP / PISP** | **PISP / DFSP** | Propose changes to the current state of the permissions relating to a particular authorization request. | — |
| `PUT /tppConsentRequests/{ID}` | **DFSP** | **PISP** | Return the current state of the permissions relating to a particular authorization request. | — |
| `PUT /tppConsentRequests/{ID}/error` | **DFSP** | **PISP** | Inform the caller if the server is unable to complete the consent request or a processing error occurs. | — |

---

## API Reference

### Requests

This section describes the services that can be requested by a client on the API resource **/tppConsentRequests**.

#### `GET /tppConsentRequests/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppConsentRequests/{ID}` | `PUT /tppConsentRequests/{ID}/error` |

The HTTP request `GET /tppConsentRequests/{ID}` is used to get information about a previously requested consent. The {ID} in the URI should contain the **requestId** that was assigned to the request by the PISP when the PISP originated the request.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | The **requestId** that was assigned to the request by the PISP when the PISP originated the request. |

---

#### `POST /tppConsentRequests`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppConsentRequests/{ID}` | `PUT /tppConsentRequests/{ID}/error` |

The HTTP request `POST /tppConsentRequests` is used to request a DFSP to grant access to one or more accounts owned by a customer of the DFSP for the PISP who sends the request.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **consentRequestId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the consent request object. The ID should be reused for resends of the same consent request. A new ID should be generated for each new consent request. |
| **partyIdInfo** | 1 | [PartyIdInfo](#428-partyidinfo) | The identifier of the customer on behalf of whom the consent request is being made. |
| **scopes** | 1..n | [Scope](#431-scope) | One or more requests for access to a particular account. In each case, the address of the account and the types of access required are given. |
| **authChannels** | 1..n | [ConsentRequestChannelType](#54-consentrequestchanneltype) | A collection of the types of authentication that the DFSP may use to verify that its customer has in fact requested access for the PISP to the accounts requested. |
| **callbackUri** | 0..1 | [Uri](#438-uri) | The callback URI that the user will be redirected to after completing verification via the WEB authorization channel |

---

### Callbacks

This section describes the callbacks that are used by the server under the resource **/tppConsentRequests**.

#### `PATCH /tppConsentRequests/{ID}`

| Caller → Receiver |
| --- |
| **DFSP / PISP** → **PISP / DFSP** |

When a party intends to change the content of a consent request, it can do this via the `PATCH /tppConsentRequests/{ID}` resource. The syntax of this call complies with the JSON Merge Patch specification ([RFC7386](https://tools.ietf.org/html/rfc7386)) rather than the JSON Patch specification ([RFC6902](https://tools.ietf.org/html/rfc6902)). I.e. the `PATCH /tppConsentRequests/{ID}` resource contains a set of proposed changes to the current state of the permissions relating to a particular authorization request. The data model for this call is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **scopes** | 0..n | [Scope](#431-scope) | One or more requests for access to a particular account. In each case, the address of the account and the types of access required are given. |
| **authChannels** | 0..1 | [ConsentRequestChannelType](#413-consentrequestchanneltype) | The authorization channel chosen by the DFSP from the list of supported authorization channels proposed by the PISP in the original request. |
| **callbackUri** | 0..1 | [Uri](#438-uri) | The callback URI that the user will be redirected to after completing verification via the WEB authorization channel |
| **authUri** | 0..1 | [Uri](#438-uri) | The URI that the PISP should call to complete the linking procedure if completion is required. |
| **authToken** | 0..1 | [BinaryString](#410-binarystring) | The bearer token given to the PISP by the DFSP as part of the out-of-loop authentication process |

---

#### `PUT /tppConsentRequests/{ID}`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

When a PISP requests a series of permissions from a DFSP on behalf of a DFSP's customer, not all the permissions requested may be granted by the DFSP. Conversely, the out-of-loop authorization process may result in additional privileges being granted by the account holder to the PISP. The `PUT /tppConsentRequests/{ID}` resource returns the current state of the permissions relating to a particular authorization request. The data model for this call is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **Scopes** | 1..n | [Scope](#431-scope) | One or more requests for access to a particular account. In each case, the address of the account and the types of access required are given. |
| **authChannels** | 1 | [ConsentRequestChannelType](#413-consentrequestchanneltype) | The authorization channel chosen by the DFSP from the list of supported authorization channels proposed by the PISP in the original request. |
| **callbackUri** | 0..1 | [Uri](#438-uri) | The callback URI that the user will be redirected to after completing verification via the WEB authorization channel |
| **authUri** | 0..1 | [Uri](#438-uri) | The URI that the PISP should call to complete the linking procedure if completion is required. |
| **authToken** | 0..1 | [BinaryString](#410-binarystring) | The bearer token given to the PISP by the DFSP as part of the out-of-loop authentication process |

---

#### `PUT /tppConsentRequests/{ID}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

This section describes the error callbacks that are used by the server under the resource **/tppConsentRequests**.

If the server is unable to complete the consent request, or if an out-of-loop processing error or another processing error occurs, the error callback `PUT /tppConsentRequests/{ID}/error` is used. The {ID} in the URI should contain the {ID} that was used in the `GET /tppConsentRequests/{ID}` request or the `POST /tppConsentRequests` request. The data model for this resource is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#419-errorinformation) | Error code, category description. |
