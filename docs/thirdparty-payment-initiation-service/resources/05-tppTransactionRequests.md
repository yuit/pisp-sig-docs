# tppTransactionRequests (/tppTransactionRequests)

> The **/tppTransactionRequests** resource is analogous to the **/transactionRequests** resource described in Section 6.4 of Ref. 1 above. The PISP uses it to request the owner of the PISP's customer's account to transfer a specified amount from the customer's account with the DFSP to a named Payee.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppTransactionRequests/{ID}` | **PISP** | **DFSP** | Get information relating to a previously issued transaction request. | `PUT /tppTransactionRequests/{ID}` or `PUT /tppTransactionRequests/{ID}/error` |
| `POST /tppTransactionRequests` | **PISP** | **DFSP** | Request the creation of a transaction request on the server for the transfer described in the request. | `PUT /tppTransactionRequests/{ID}` or `PUT /tppTransactionRequests/{ID}/error` |
| `PUT /tppTransactionRequests/{ID}` | **DFSP** | **PISP** | Return the response for a previously issued transaction request. | — |
| `PUT /tppTransactionRequests/{ID}/error` | **DFSP** | **PISP** | Inform the caller that an error has occurred in fulfilling the transaction request. | — |

---

## API Reference

### Requests

This section describes the services that a client can request on the **/tppTransactionRequests** resource.

#### `GET /tppTransactionRequests/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppTransactionRequests/{ID}` | `PUT /tppTransactionRequests/{ID}/error` |

The HTTP request `GET /tppTransactionRequests/{ID}` is used to get information relating to a previously issued transaction request. The {ID} in the request should match the transactionRequestId which was given when the transaction request was created (see Section 3.1.7.1.2 below).

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | Should match the transactionRequestId which was given when the transaction request was created (see Section 3.1.7.1.2 below). |

---

#### `POST /tppTransactionRequests`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppTransactionRequests/{ID}` | `PUT /tppTransactionRequests/{ID}/error` |

The HTTP request `POST /tppTransactionRequests` is used to request the creation of a transaction request on the server for the transfer described in the request.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **transactionRequestId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the transaction request object. The ID should be reused for resends of the same transaction request. A new ID should be generated for each new transaction request. |
| **payee** | 1 | [Party](#427-party) | Information about the Payee in the proposed financial transaction. |
| **payer** | 1 | [PartyIdInfo](#428-partyidinfo) | Information about the Payer type, id, sub-type/id, FSP Id in the proposed financial transaction. |
| **amount** | 1 | [Money](#425-money) | Requested amount to be transferred from the Payer to Payee. |
| **transactionType** | 1 | [TransactionType](#436-transactiontype) | Type of transaction |
| **note** | 0..1 | [Note](#426-note) | Reason for the transaction request, intended for the Payer. |
| **authenticationType** | 0..1 | [AuthenticationType](#47-authenticationtype) | OTP, FIDO or QR Code, otherwise empty. |
| **expiration** | 0..1 | [DateTime](#418-datetime) | Can be set to get a quick failure in case the peer FSP takes too long to respond. Also, it may be beneficial for Consumer, Agent, Merchant to know that their request has a time limit. |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment. |

---

### Callbacks

The following callbacks are supported for the **/tppTransactionRequests** resource.

#### `PUT /tppTransactionRequests/{ID}`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

The `PUT /tppTransactionRequests/{ID}` resource will have the following content. The {ID} in the request should match the transactionRequestId which was given when the transaction request was created (see Section 3.1.7.1.2 below).

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **transactionRequestId** | 1 | [CorrelationId](#415-correlationid) | The unique identifier of the transaction request to which this is a response. |
| **challenge** | 1 | [BinaryString](#410-binarystring) | The challenge that the PISP's client is to sign. |
| **transactionId** | 1 | [CorrelationId](#415-correlationid) | The unique identifier for the proposed transaction. It is set by the payer DFSP and signed by the payee DFSP as part of the terms of the transfer |
| **transferAmount** | 1 | [Money](#425-money) | The amount that will be debited from the sending customer's account as a consequence of the transaction. |
| **payeeReceiveAmount** | 1 | [Money](#425-money) | The amount that will be credited to the receiving customer's account as a consequence of the transaction. |
| **fees** | 1 | [Money](#425-money) | The amount of fees that the paying customer will be charged as part of the transaction. |
| **payer** | 1 | [Party](#427-party) | Information about the Payer in the proposed transaction |
| **payee** | 1 | [Party](#427-party) | Information about the Payee in the proposed transaction |
| **transactionType** | 1 | [TransactionType](#436-transactiontype) | The type of the transaction. |
| **condition** | 1 | [IlpCondition](#424-ilpcondition) | The condition returned by the payee DFSP to the payer DFSP as a cryptographic guarantee of the transfer. |
| **expiration** | 1 | [DateTime](#418-datetime) | The time by which the transfer must be completed, set by the payee DFSP. |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment. |

---

#### `PUT /tppTransactionRequests/{ID}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

This section describes the error callbacks that are used by the server under the resource **/tppTransactionRequests**.

The `PUT /tppTransactionRequests/{ID}/error` resource will have the same content as the `PUT /transactionRequests/{ID}/error` resource described in Section 6.4.5.1 of Ref. 1 above.
