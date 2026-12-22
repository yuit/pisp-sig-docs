# tppConsents (/tppConsents)

> The **/tppConsents** resource is used to negotiate a series of permissions between the PISP and the DFSP which owns the account(s) on behalf of which the PISP wants to transact.
>
> The **/tppConsents** request is originally sent to the PISP by the DFSP following the original consent request process described in Section 3.4 above. At the close of this process, the DFSP which owns the customer's account(s) will have satisfied itself that its customer really has requested that the PISP be allowed access to their accounts, and will have defined the accounts in question and the type of access which is to be granted.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /tppConsents/{ID}` | **DFSP** | **PISP** | Enquire after the status of a consent. | `PUT /tppConsents/{ID}` or `PUT /tppConsents/{ID}/error` |
| `POST /tppConsents` | **DFSP** | **PISP** | Request the creation of a consent for interactions between a PISP and the DFSP who owns the account. | `PUT /tppConsents/{ID}` or `PUT /tppConsents/{ID}/error` |
| `DELETE /tppConsents/{ID}` | **PISP / DFSP** | **DFSP / PISP** | Request the deletion of a previously agreed consent. | `PUT /tppConsents/{ID}` or `PUT /tppConsents/{ID}/error` |
| `PATCH /tppConsents/{ID}` | **PISP** | **DFSP** | Propose changes to the current state of the permissions relating to a particular authorization grant. | — |
| `PUT /tppConsents/{ID}` | **PISP** | **DFSP** | Return information relating to the *consent* object whose *consentId* is given in the URI. | — |
| `PUT /tppConsents/{ID}/error` | **PISP** | **DFSP** | Inform the caller if the server is unable to complete the consent or a processing error occurs. | — |

---

## API Reference

### Requests

The **/tppConsents** resource will support the following requests.

#### `GET /tppConsents/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppConsents/{ID}` | `PUT /tppConsents/{ID}/error` |

The `GET /tppConsents/{ID}` resource allows a party to enquire after the status of a consent. The {ID} used in the URI of the request should be the consent request ID which was used to identify the consent when it was created.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | The consent request ID which was used to identify the consent when it was created. |

---

#### `POST /tppConsents`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP** → **PISP** | `PUT /tppConsents/{ID}` | `PUT /tppConsents/{ID}/error` |

The `POST /tppConsents` request is used to request the creation of a consent for interactions between a PISP and the DFSP who owns the account which a PISP's customer wants to allow the PISP access to.

**Data Model**

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **consentId** | 1 | [CorrelationId](#415-correlationid) | Common ID between the PISP and the Payer DFSP for the consent object. The ID should be reused for resends of the same consent. A new ID should be generated for each new consent. |
| **consentRequestId** | 1 | [CorrelationId](#415-correlationid) | The ID given to the original consent request on which this consent is based. |
| **initiatorId** | 1 | [FspId](#421-fspid) | The ID of the PISP associated with the consent. |
| **issuerId** | 1 | [FspId](#421-fspid) | The ID of the DFSP which created the consent. |
| **scopes** | 1..n | [Scope](#431-scope) | One or more accounts on which the DFSP is prepared to grant specified permissions to the PISP. |
| **credential** | 0..1 | [Credential](#416-credential) | The credential which is being used to support the consents. |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment |

---

#### `DELETE /tppConsents/{ID}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP / DFSP** → **DFSP / PISP** | `PUT /tppConsents/{ID}` | `PUT /tppConsents/{ID}/error` |

The `DELETE /tppConsents/{ID}` request is used to request the deletion of a previously agreed consent. The switch should be sure not to delete the consent physically; instead, information relating to the consent should be marked as deleted and requests relating to the consent should not be honoured.

Note: the ALS should verify that the participant who is requesting the deletion is either the initiator named in the consent or the account holding institution named in the consent. If any other party attempts to delete a consent, the request should be rejected, and an error raised.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **ID** | — | The ID of the previously agreed consent. |

---

### Callbacks

The **/tppConsents** resource will support the following callbacks:

#### `PATCH /tppConsents/{ID}`

| Caller → Receiver |
| --- |
| **PISP** → **DFSP** |

When a party intends to change the content of a consent, it can do this via the `PATCH /tppConsents/{ID}` resource. The syntax of this call complies with the JSON Merge Patch specification ([RFC7386](https://tools.ietf.org/html/rfc7386)) rather than the JSON Patch specification ([RFC6902](https://tools.ietf.org/html/rfc6902)). The `PATCH /tppConsents/{ID}` resource contains a set of proposed changes to the current state of the permissions relating to a particular authorization grant. The data model for this call is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **scopes** | 0..n | [Scope](#431-scope) | The scopes covered by the consent. |
| **consentState** | 0 | [CredentialState](#56-credentialstate) | State of the consent |
| **credential** | 0 | | |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment |

---

#### `PUT /tppConsents/{ID}`

| Caller → Receiver |
| --- |
| **PISP** → **DFSP** |

The `PUT /tppConsents/{ID}` resource is used to return information relating to the *consent* object whose *consentId* is given in the URI. The data returned by the call is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **scopes** | 1..n | [Scope](#431-scope) | The scopes covered by the consent. |
| **consentState** | 1 | [ConsentState](#56-credentialstate) | State of the consent |
| **credential** | 1 | [Credential](#416-credential) | Information about the challenge which relates to the consent. |
| **extensionList** | 0..1 | [ExtensionList](#420-extensionlist) | Optional extension, specific to deployment |

---

#### `PUT /tppConsents/{ID}/error`

| Caller → Receiver |
| --- |
| **PISP** → **DFSP** |

This section describes the error callbacks that are used by the server under the resource **/tppConsents**.

If the server is unable to complete the consent, or if an out-of-loop processing error or another processing error occurs, the error callback `PUT /tppConsents/{ID}/error` is used. The {ID} in the URI should contain the {ID} that was used in the `GET /tppConsents/{ID}` request or the `POST /tppConsents` request. The data model for this resource is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#419-errorinformation) | Error code, category description. |
