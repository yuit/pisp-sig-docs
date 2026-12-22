# tppVerifications (/tppVerifications)

> The **/tppVerifications** resource is used by a Payer DFSP to verify that an authorization response received from a PISP was signed using the correct key, in cases where the authentication service to be used is implemented by the switch and not internally by the DFSP. The DFSP sends the original challenge and the signed response to the authentication service, together with the consent ID to be used for the verification. The authentication service compares the response with the result of signing the challenge with the private key associated with the consent ID, and, if the two match, it returns a positive result. Otherwise, it returns an error.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppVerifications/{ID}` | **DFSP** | **FIDO** | Get information regarding a previously created or requested authorization. | `PUT /tppVerifications/{ID}` or `PUT /tppVerifications/{ID}/error` |
| `POST /tppVerifications` | **DFSP** | **FIDO** | Request confirmation from an authentication service that a challenge has been signed using the correct private key. | `PUT /tppVerifications/{ID}` or `PUT /tppVerifications/{ID}/error` |
| `PUT /tppVerifications/{ID}` | **FIDO** | **DFSP** | Inform the client of the result of an authorization check. | — |
| `PUT /tppVerifications/{ID}/error` | **FIDO** | **DFSP** | Inform the caller if the server is unable to complete the authorization request or another processing error occurs. | — |

---

## API Reference

### Requests

The **tppVerifications** resource supports the endpoints described below.

#### `GET /tppVerifications/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **FIDO** | `PUT /tppVerifications/{ID}` | `PUT /tppVerifications/{ID}/error` |

The HTTP request `GET /tppVerifications/{ID}` is used to get information regarding a previously created or requested authorization. The {ID} in the URI should contain the verification request ID (see Section 3.1.9.1.2 below) that was used for the creation of the transfer.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | The verification request ID (see Section 3.1.9.1.2 below) that was used for the creation of the transfer. |

---

#### `POST /tppVerifications`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **FIDO** | `PUT /tppVerifications/{ID}` | `PUT /tppVerifications/{ID}/error` |

The `POST /tppVerifications` resource is used to request confirmation from an authentication service that a challenge has been signed using the correct private key.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **verificationRequestId** | 1 | [CorrelationId](../../data-models/element-definitions.md#reused-types-fspiop-ref-1) | Common ID between the DFSP and authentication service for the verification request object. The ID should be reused for resends of the same authorization request. A new ID should be generated for each new authorization request. |
| **challenge** | 1 | [Challenge](../../data-models/element-definitions.md#challenge) | The challenge originally sent to the PISP |
| **value** | 1 | [AuthenticationValue](../../data-models/element-definitions.md#authenticationvalue) | The signed challenge returned by the PISP. |
| **consentId** | 1 | [CorrelationId](../../data-models/element-definitions.md#reused-types-fspiop-ref-1) | Common Id between the DFSP and the authentication service for the agreement against which the authentication service is to evaluate the signature |

---

### Callbacks

This section describes the callbacks that are used by the server for services provided by the resource **/tppVerifications**.

#### `PUT /tppVerifications/{ID}`

| Caller → Receiver |
| --- |
| **FIDO** → **DFSP** |

The callback `PUT /tppVerifications/{ID}` is used to inform the client of the result of an authorization check. The {ID} in the URI should contain the authorizationRequestId (see Section 3.1.9.1.2 below) which was used to request the check, or the {ID} that was used in the `GET /tppVerifications/{ID}`. The data model for this resource is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **authorizationResponse** | 1 | [AuthenticationResponse](../../data-models/enumerations.md#authenticationresponse) | The result of the authorization check. |

---

#### `PUT /tppVerifications/{ID}/error`

| Caller → Receiver |
| --- |
| **FIDO** → **DFSP** |

If the server is unable to complete the authorization request, or another processing error occurs, the error callback `PUT /tppVerifications/{ID}/error` is used. The {ID} in the URI should contain the {ID} that was used in the call which requested the authorization. The data model for this resource is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](../../data-models/element-definitions.md#reused-types-fspiop-ref-1) | Error code, category description. |
