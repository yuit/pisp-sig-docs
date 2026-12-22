# tppAccounts (/tppAccounts)

> The **/tppAccounts** resource is used to request information from a DFSP relating to the accounts it holds following from the /tppAccountsRequest API flow that is used to obtain permission for this request. The Correlation Id (accountRequestId) provided refers to the original authentication request, and the signed challenge that must be validated to complete the authentication. The PartyInfomation for this request will need to be looked up based on the account request Id provided.
>
> The `PUT /tppAccounts` provides the account information to the PISP who can then display the names of the accounts to the user, and allow the user to select the accounts with which they wish to link via the PISP.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppAccounts/{accountRequestId}/{SignedChallenge}` | **PISP** | **DFSP** | Lookup information about the requested Party's accounts. | `PUT /tppAccounts/{accountRequestId}` or `PUT /tppAccounts/{accountRequestId}/error` |
| `PUT /tppAccounts/{accountRequestId}` | **DFSP** | **PISP** | Inform the requester of the result of a request for accounts information. | — |
| `PUT /tppAccounts/{accountRequestId}/error` | **DFSP** | **PISP** | Inform the requester that an account list request has given rise to an error. | — |

---

## API Reference

### Requests

This section describes the services that a PISP can request on the **/tppAccounts** resource.

#### `GET /tppAccounts/{accountRequestId}/{SignedChallenge}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **DFSP** | `PUT /tppAccounts/{accountRequestId}` | `PUT /tppAccounts/{accountRequestId}/error` |

The HTTP request `GET /tppAccounts/{accountRequestId}/{SignedChallenge}` is used to lookup information about the requested Party's accounts, defined by {accountRequestId} and {ID} (for example, `GET /tppAccounts/12345/56789`).

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **accountRequestId** | [CorrelationId](#415-correlationid) | Refers to the original authentication request. |
| **SignedChallenge** | — | The signed challenge that must be validated to complete the authentication. |

---

### Callbacks

The responses for the **/tppAccounts** resource are as follows.

#### `PUT /tppAccounts/{accountRequestId}`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

The `PUT /tppAccounts/{accountRequestId}` response is used to inform the requester of the result of a request for accounts information. The identifier type and the identifier ID given in the call are the values given in the original request (see [`GET /tppAccounts/{accountRequestId}/{SignedChallenge}`](#get-tppaccountsaccountrequestidsignedchallenge) above).

The data content of the message is given below.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **accountList** | 1 | [AccountList](#43-accountlist) | Information about the accounts that the DFSP associates with the identifier sent by the PISP. |

---

#### `PUT /tppAccounts/{accountRequestId}/error`

| Caller → Receiver |
| --- |
| **DFSP** → **PISP** |

The `PUT /tppAccounts/{accountRequestId}/error` response is used to inform the requester that an account list request has given rise to an error. The identifier type and the identifier ID given in the call are the values given in the original request (see [`GET /tppAccounts/{accountRequestId}/{SignedChallenge}`](#get-tppaccountsaccountrequestidsignedchallenge) above).

The data content of the message is given below.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#419-errorinformation) | The result of the authentication check carried out by the authentication service. |
