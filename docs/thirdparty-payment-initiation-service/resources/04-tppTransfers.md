# tppTransfers (/tppTransfers)

> The **/tppTransfers** resource is analogous to the **/transfers** resource described in Section 6.6 of Ref. 1 above. The PISP uses it to request the DFSP to execute a transfer. If the DFSP has included a challenge in its response to the **tppTransactionRequests** request which the PISP sent to initiate the transfer sequence, then the PISP includes the signed challenge in its request to the DFSP to execute the challenge

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppTransfers/{ID}` | **DFSP** | **PISP** | Get information relating to a previously issued authorization request. | `PUT /tppTransfers/{ID}` or `PUT /tppTransfers/{ID}/error` |
| `POST /tppTransfers` | **DFSP** | **PISP** | Request the validation by a customer for the transfer described in the request. | `PUT /tppTransfers/{ID}` or `PUT /tppTransfers/{ID}/error` |
| `PUT /tppTransfers/{ID}` | **PISP** | **DFSP** | Return the transfer response for a previously issued `POST /tppTransfers` request. | — |
| `PUT /tppTransfers/{ID}/error` | **DFSP** | **PISP** | Inform the caller that an error has occurred in fulfilling the transfer request. | — |

---

## API Reference

### Requests

This section describes the services that a client can request on the **/tppTransfers** resource.

#### `GET /tppTransfers/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppTransfers/{ID}` | `PUT /tppTransfers/{ID}/error` |

The HTTP request `GET /tppTransfers/{ID}` is used to get information relating to a previously issued authorization request. The {ID} in the request should match the executionRequestId which was given when the authorization request was created.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | Should match the executionRequestId which was given when the authorization request was created. |

---

#### `POST /tppTransfers`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppTransfers/{ID}` | `PUT /tppTransfers/{ID}/error` |

The HTTP request `POST /tppTransfers` is used to request the validation by a customer for the transfer described in the request.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **executionRequestId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the execution request object. The ID should be reused for resends of the same execution request. A new ID should be generated for each new execution request. |
| **transactionRequestId** | 1 | [CorrelationId](#415-correlationid) | The unique identifier of the transaction request for which execution is being requested. |
| **authenticationInfo** | 0..1 | [AuthenticationInfo](#415-correlationid) | Evidence that the challenge issued by the DFSP was correctly signed by the PISP application, and therefore that the customer has authorized the transfer. |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment. |

---

### Callbacks

The following callbacks are supported for the **/tppTransfers** resource.

#### `PUT /tppTransfers/{ID}`

| Caller → Receiver |
| --- |
| **PISP** → **DFSP** |

The value in the {ID} field will be the executionRequestId that was included in the `POST /tppTransfers` to which this is a response. The `PUT /tppTransfers/{ID}` resource will have the same content as the `PUT /transfers/{ID}` resource described in Section 6.6.4.1 of Ref. 1 above.

---

#### `PUT /tppTransfers/{ID}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

This section describes the error callbacks that are used by the server under the resource **/tppTransfers**.

The `PUT /tppTransfers/{ID}/error` resource will have the same content as the `PUT /transfers/{ID}/error` resource described in Section 6.6.5.1 of Ref. 1 above.
