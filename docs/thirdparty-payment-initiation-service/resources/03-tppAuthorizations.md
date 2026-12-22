# tppAuthorizations (/tppAuthorizations)

> The **/tppAuthorizations** resource is used by a Payer DFSP to request authorization from the Payer to make a payment. This use case is applicable when the Payer DFSP receives a request to pay (a Payee initiated payment) and chooses to authorize the payment through the third party provider. This functionality is analogous to the authorisation provided in the **/tppTransfers** resource described in Section 3.1.10 below. On receipt of the request to pay, the Payer DFSP uses it to request authorisation through the PISP to execute a transfer. If the DFSP must included a challenge in its response to the **tppTransactionRequests** request which the PISP sent to initiate the transfer sequence, then the PISP includes the signed challenge in its request to the DFSP to execute the challenge:
>
> 1. Display the information defining the terms of a proposed transfer to its customer;
> 2. Obtain the customer's confirmation that they want the transfer to proceed;
> 3. Return a signed version of the terms which the DFSP can use to verify the consent

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppAuthorizations/{ID}` | **DFSP** | **PISP** | Get information relating to a previously issued authorization request. | `PUT /tppAuthorizations/{ID}` or `PUT /tppAuthorizations/{ID}/error` |
| `POST /tppAuthorizations` | **DFSP** | **PISP** | Request the validation by a customer for the transfer described in the request. | `PUT /tppAuthorizations/{ID}` or `PUT /tppAuthorizations/{ID}/error` |
| `PUT /tppAuthorizations/{ID}` | **PISP** | **DFSP** | Return the authorization response for a previously issued authorization request. | — |
| `PUT /tppAuthorizations/{ID}/error` | **DFSP** | **PISP** | Inform the caller that an error has occurred in fulfilling the authorization request. | — |

---

## API Reference

### Requests

This section describes the services that a client can request on the **/tppAuthorizations** resource.

#### `GET /tppAuthorizations/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppAuthorizations/{ID}` | `PUT /tppAuthorizations/{ID}/error` |

The HTTP request `GET /tppAuthorizations/{ID}` is used to get information relating to a previously issued authorization request. The {ID} in the request should match the authorizationRequestId executionRequestId which was given when the authorization request was created.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | Should match the authorizationRequestId executionRequestId which was given when the authorization request was created. |

---

#### `POST /tppAuthorizations`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppAuthorizations/{ID}` | `PUT /tppAuthorizations/{ID}/error` |

The HTTP request `POST /tppAuthorizations` is used to request the validation by a customer for the transfer described in the request.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **authorizationRequestId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the transaction execution request object. The ID should be reused for resends of the same transaction execution request. A new ID should be generated for each new transaction execution request. |
| **transactionRequestId** | 1 | [CorrelationId](#415-correlationid) | The unique identifier of the transaction request for which authorization execution is being requested. |
| **challengeauthenticationInfo** | 0..1 | [BinaryString](#410-binarystring)[AuthenticationInfo](#45-authenticationinfo) | The challenge that the PISP's client is to signEvidence that the challenge issued by the DFSP was correctly signed by the PISP application, and therefore that the customer has authorized the transfer. |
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

### Callbacks

The following callbacks are supported for the **/tppAuthorizations** resource.

#### `PUT /tppAuthorizations/{ID}`

| Caller → Receiver |
| --- |
| **PISP** → **DFSP** |

The value in the {ID} field will be the executionRequestId that was included in the `POST /tppAuthorizations` to which this is a response. The `PUT /tppAuthorizations/{ID}` resource will have the same content as the `PUT /tppAuthorizations/{ID}` resource described in Section 6.6.4.1 of Ref. 1 above.

---

#### `PUT /tppAuthorizations/{ID}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

This section describes the error callbacks that are used by the server under the resource **/tppAuthorizations**.

The `PUT /tppAuthorizations/{ID}/error` resource will have the same content as the `PUT /tppAuthorizations/{ID}/error` resource described in Section 6.6.5.1 of Ref. 1 above.
