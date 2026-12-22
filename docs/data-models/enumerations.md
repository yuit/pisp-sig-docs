# Enumerations

> Enumerations defined or extended for the PISP API v2.0 specification, alongside enumerations reused from [Ref. 1](../references.md).

## At a Glance

| Enumeration | Base Type | Origin | Summary |
| --- | --- | --- | --- |
| [AuthenticationResponse](#authenticationresponse) | Enum of String | New | Result of authenticating a FIDO challenge. |
| [AuthorizationChannelType](#authorizationchanneltype) | Enum of String(1..32) | Extends [Ref. 1](../references.md) ([AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#authenticationtype-enum)) | Extension of the Ref. 1 AuthenticationType enumeration. |
| [ConsentRequestChannelType](#consentrequestchanneltype) | Enum of String(1..32) | New | Authorization channels supported by a PISP for consent requests. |
| [ConsentStatusType](#consentstatustype) | Enum of String(1..32) | New | Allowed status values that a consent item can have. |
| [CredentialState](#credentialstate) | Enum of String(1..32) | New | Allowed values for the state of a credential. |
| [CredentialType](#credentialtype) | Enum of String | New | Allowed values for the type of credential associated with a permission. |
| [PartyIdType](#partyidtype) | Enum of String | Extends [Ref. 1](../references.md) ([PartyIdType enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#partyidtype-enum)) | Extended party identifier types including third-party account links. |
| [ScopeEnumeration](#scopeenumeration) | Enum of String(1..32) | New | Allowed actions a PISP or DFSP can request or perform on a linked account. |
| [ServiceType](#servicetype) | Enum of String(1..32) | New | Types of participant roles queryable using the `/services` resource. |
| [TokenBindingStateStatus](#tokenbindingstatestatus) | Enum of String | New | Possible status values for a token binding state object. |
| [WebAuthenticationType](#webauthenticationtype) | Enum of String | New | Type of a web authentication credential. |

---

## Enumerations

### AuthenticationResponse

| Base Type | Origin |
| --- | --- |
| Enum of String | New |

The AuthenticationResponse enumeration describes the result of authenticating a FIDO challenge.

| Value | Description |
| --- | --- |
| **VERIFIED** | The challenge was correctly signed. |
| **REJECTED** | The challenge was not correctly signed. |
| **RESEND** | A problem occurred. Please re-submit. |

---

### AuthorizationChannelType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | Extends [Ref. 1](../references.md) ([AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#authenticationtype-enum)) |

This is an extension of the [AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#authenticationtype-enum) in [Ref. 1](../references.md).

| Value | Description |
| --- | --- |
| **U2F** | A FIDO challenge |

---

### ConsentRequestChannelType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

| Value | Description |
| --- | --- |
| **WEB** | PISP can support authorization via a web-based login |
| **OTP** | PISP can support authorization via a One Time PIN |

---

### ConsentStatusType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The ConsentStatusType enumeration describes the allowed status values that a consent item can have. These are as follows:

| Value | Description |
| --- | --- |
| **PENDING** | The consent item has been proposed but not yet approved. |
| **VERIFIED** | The consent item has been verified and approved. |

---

### CredentialState

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

This contains the allowed values for the state of a credential state

| Value | Description |
| --- | --- |
| **RECEIVED** | FIDO Server has received the credential. |
| **PENDING** | Authentication service is validating the credential. |
| **COMPLETED** | Authentication service has successfully validated the credential. |
| **REJECTED** | Authentication service has rejected the credential. |
| **VERIFIED** | Authentication service has verified the credential |

---

### CredentialType

| Base Type | Origin |
| --- | --- |
| Enum of String | New |

The CredentialType enumeration contains the allowed values for the type of credential which is associated with a permission.

| Value | Description |
| --- | --- |
| **FIDO** | The credential is based on a FIDO challenge. Its payload is a PublicKeyCredential object. |
| **GENERIC** | The credential is based on a simple public key validation. Its payload is a GenericCredential object |

---

### PartyIdType

| Base Type | Origin |
| --- | --- |
| Enum of String | Extends [Ref. 1](../references.md) ([PartyIdType enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#partyidtype-enum)) |

The [PartyIdType](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#partyidtype-enum) enumeration is extended for PISPs to include a definition for the identifier which represents a link between a specific PISP and an account at a DFSP which a customer has given the PISP permission to access.

| Value | Description |
| --- | --- |
| **THIRD_PARTY_LINK** | A third-party link which represents an agreement between a specific PISP and a customer's account at a DFSP. The content of the link is created by the DFSP at the time when it gives permission to the PISP for specific access to a given account. |

---

### ScopeEnumeration

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

| Value | Description |
| --- | --- |
| **BALANCE_ENQUIRY** | PISP can request a balance for the linked account |
| **FUNDS_TRANSFER** | PISP can request a transfer of funds from the linked account in the DFSP |
| **STATEMENT** | PISP can request a statement of individual transactions on a user's account |
| **PAYMENT_REQUEST** | PISP can initiate a payment request into the user's linked account |
| **VERIFY_PAYMENT** | DFSP can request payer authorisation for a payee initiated payment request |

---

### ServiceType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The **ServiceType** enumeration describes the types of role for which a DFSP may query using the **/services** resource.

| Value | Description |
| --- | --- |
| **THIRD_PARTY_DFSP** | DFSPs which will support linking with PISPs |
| **PISP** | PISPs |
| **FXP** | PISPs |
| **FIDO_SERVER** | Servers which provide FIDO authentication services |

---

### TokenBindingStateStatus

| Base Type | Origin |
| --- | --- |
| Enum of String | New |

The TokenBindingStateStatus enumeration describes the possible status values for a token binding state object associated with a public key credential. It forms part of the [**TokenBindingState**](#434-tokenbindingstate) object.

| Value | Description |
| --- | --- |
| **supported** | The client supports token binding but did not negotiate with the relying party. |
| **present** | Token binding was used already. |

---

### WebAuthenticationType

| Base Type | Origin |
| --- | --- |
| Enum of String | New |

The **WebAuthenticationType** enumeration defines the type of a web authentication credential. It forms part of the [**AuthenticatorAttestationResponse**](#49-authenticatorattestationresponse) object.

| Value | Description |
| --- | --- |
| **webauthn.get** | An existing credential was retrieved |
| **webauthn.create** | A new credential was created |

---

## Reused Enumerations (FSPIOP Ref. 1)

The following enumerations are used without modification from [Ref. 1](../references.md).

| Enumeration | FSPIOP Ref. 1 Section | Notes |
| --- | --- | --- |
| **AuthorizationResponse** | [AuthorizationResponse enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#authorizationresponse-enum) | The **AuthorizationResponseType** enumeration is the same as the [AuthorizationResponse enum](https://docs.mojaloop.io/technical/api/fspiop/logical-data-model.html#authorizationresponse-enum) in [Ref. 1](../references.md). |
