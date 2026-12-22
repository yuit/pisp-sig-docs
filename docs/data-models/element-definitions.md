# Element Definitions

> Element definitions defined or extended for the PISP API v2.0 specification, alongside types reused from [Ref. 1](../references.md).

## At a Glance

| Type | Base Type | Origin | Summary |
| --- | --- | --- | --- |
| [AccountAddress](#accountaddress) | String(1..1023) | New | Variable-length routable address identifying an account within a participant's domain. |
| [AuthenticationChannel](#authenticationchannel) | Enum of String(1..32) | New | Type of out-of-loop authentication used to verify customer consent for a PISP. |
| [AuthenticationResponse](#authenticationresponse) | Enum of String | New | Enumeration representing the result of authenticating a FIDO challenge. |
| [AuthenticationType](#authenticationtype) | Enum of String(1..32) | Extends [Ref. 1](../references.md) ([AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationtype-enum)) | Authentication type enumerated by `AuthorizationChannelType`. |
| [AuthenticationValue](#authenticationvalue) | Conditional (adds BinaryString for U2F) | Extends [Ref. 1](../references.md) ([AuthenticationValue element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationvalue-element)) | Response value returned by the recipient of an authorization request. |
| [ConsentRequestChannelType](#consentrequestchanneltype) | Enum of String(1..32) | New | Instance of the `ConsentRequestChannelType` enumeration. |
| [ConsentState](#consentstate) | Enum of String(1..32) | New | Status of a consent request. |
| [CredentialState](#credentialstate) | Enum of String(1..32) | New | State of a credential request. |
| [ScopeAction](#scopeaction) | Enum of String(1..32) | New | Access type a PISP can request from or be granted by a DFSP. |
| [ServiceType](#servicetype) | Enum of String(1..32) | New | Type of service queried to list participating scheme providers. |
| [Uri](#uri) | String | New | Canonical JSON string restricted by a URI regular expression. |
| [Account](#account) | Object | New | Information relating to an account. |
| [AccountList](#accountlist) | Object | New | List of accounts that a party controls. |
| [AuthenticatorAttestationResponse](#authenticatorattestationresponse) | Object | New | Information relating to a credential created by a PISP on a user's device. |
| [Challenge](#challenge) | Object | New | FIDO challenge and its associated signature. |
| [Credential](#credential) | Object | New | Information about a challenge exchanged with an authentication service. |
| [GenericCredential](#genericcredential) | Object | New | Payload for a credential validated by public-key signature comparison. |
| [Party](#party) | Object | Extends [Ref. 1](../references.md) ([Party](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#party)) | Proposed revision of the Party data element to support PISP interactions. |
| [PublicKeyCredential](#publickeycredential) | Object | New | Information about a credential created on a device by a PISP. |
| [Quote](#quote) | Object | New | Transfer terms returned by a Payee DFSP in response to a quotation. |
| [Scope](#scope) | Object | New | Account identifier and requested or granted access types. |
| [TokenBindingState](#tokenbindingstate) | Object | New | State of the token binding protocol for a public key credential. |
| [Transaction](#transaction) | Object | Extends [Ref. 1](../references.md) ([Transaction](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#transaction)) | Extended Transaction type with verification and consent information. |

---

## Data Types

### AccountAddress

| Base Type | Origin |
| --- | --- |
| String(1..1023) | New |

The `AccountAddress` data type is a variable length string with a maximum size of 1023 characters.

An entity providing accounts to parties (i.e. a participant) can provide any value for an `AccountAddress` that is **routable** to that entity. It does not need to provide an address that makes the account identifiable outside the entity's domain. i.e. This is an address not an identifier.

**Constraints / Format**
- Variable length string with a maximum size of 1023 characters.
- Alphanumeric characters, upper or lower case. (Addresses are case-sensitive so that they can contain data encoded in formats such as base64url.)
- Underscore (`_`)
- Tilde (`~`)
- Hyphen (`-`)
- Period (`.`) — Addresses MUST NOT end in a period (`.`) character.

**Examples**

For example, a participant (Blue DFSP) that has been allocated the address space `moja.blue` might allocate a random UUID to the account and return the value:

```json
{
  "address": "moja.blue.8f027046-b82a-4fa9-838b-70210fcf8137",
  "currency": "ZAR"
}
```

*This address is **routable** to Blue DFSP because it uses the prefix `moja.blue`.*

Blue DFSP may also simply use their own address if that is sufficient (in combination with the remainder of the `PartyIdInfo`) to uniquely identify the payee and the destination account.

```json
{
  "address": "moja.blue",
  "currency": "ZAR"
}
```

*This address is also **routable** to Blue DFSP because it uses the prefix `moja.blue`.*

> **Note:** **IMPORTANT:** The policy for defining addresses and the life-cycle of these is at the discretion of the address space owner (the payer DFSP in this case).

---

### AuthenticationChannel

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The *AuthenticationChannel* data model is used to specify the type of out-of-loop authentication to use in verifying a customer's wish to grant permissions to a PISP.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See Section 3.2.2.2 below for more information on allowed values.

---

### AuthenticationResponse

| Base Type | Origin |
| --- | --- |
| Enum of String | New |

The **AuthenticationResponse** data type is an enumeration of type [AuthenticationResponse](./enumerations.md#authenticationresponse).

---

### AuthenticationType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | Extends [Ref. 1](../references.md) ([AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationtype-enum)) |

The **AuthenticationType** data type used in these definitions is as defined in [AuthenticationType enum](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationtype-enum) of [Ref. 1](../references.md). It is enumerated by the [AuthorizationChannelType](./enumerations.md#authorizationchanneltype) enumeration.

---

### AuthenticationValue

| Base Type | Origin |
| --- | --- |
| Conditional (adds BinaryString for U2F) | Extends [Ref. 1](../references.md) ([AuthenticationValue element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationvalue-element)) |

The AuthenticationValue data element contains a response returned by the recipient of an authorization request. It is described in [AuthenticationValue element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationvalue-element) of [Ref. 1](../references.md), and is extended to support the new authentication type used for PISP.

**Constraints / Format**
- Cardinality: `1`. Contains the authentication value. In addition to the formats defined in [Ref. 1](../references.md), when [AuthenticationType](#authenticationtype) in [AuthenticationInfo](#reused-types-fspiop-ref-1) is:
- If `U2F`: [BinaryString](#reused-types-fspiop-ref-1)

---

### ConsentRequestChannelType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The **ConsentRequestChannelType** is used to hold an instance of the ConsentRequestChannelType enumeration.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See [ConsentRequestChannelType](./enumerations.md#consentrequestchanneltype) for more information on allowed values.

---

### ConsentState

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The ConsentState type stores the status of a consent request, as described in Section 3.1.3.2.2 above.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See [ConsentStatusType](./enumerations.md#consentstatustype) for more information on allowed values.

---

### CredentialState

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The **CredentialState** data type stores the state of a credential request.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See [CredentialState](./enumerations.md#credentialstate) for more information on allowed values.

---

### ScopeAction

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The ScopeAction element contains an access type which a PISP can request from a DFSP, or which a DFSP can grant to a PISP. It must be a member of the appropriate enumeration.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See [ScopeEnumeration](./enumerations.md#scopeenumeration) for more information on allowed values.

---

### ServiceType

| Base Type | Origin |
| --- | --- |
| Enum of String(1..32) | New |

The ServiceType element contains a type of service where the requester wants a list of the participants in the scheme which provide that service. It must be a member of the appropriate enumeration.

**Constraints / Format**
- Cardinality: `1`, type: `Enum of String(1..32)`.
- See [ServiceType](./enumerations.md#servicetype) for more information on allowed values.

---

### Uri

| Base Type | Origin |
| --- | --- |
| String | New |

The API data type **Uri** is a JSON string in a canonical format that is restricted by a regular expression for interoperability reasons.

**Constraints / Format**
- The regular expression for restricting the **Uri** type is as follows:

```text
^(([^:/?#]+):)?(//([^/?#]*))?([^?#]*)(\?([^#]*))?(#(.*))?
```

---

### Account

| Kind | Origin |
| --- | --- |
| **Object** | New |

The Account data model contains information relating to an account.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **address** | 0..1 | [AccountAddress](#accountaddress) | An address which can be used to identify the account |
| **currency** | 1 | [Currency](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#currency-element) | The currency in which the account is denominated |
| **accountNickname** | 0..1 | [Name](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#name) | Display name of the account, as set by the account owning DFSP. This will normally be a type name, such as "Transaction Account" or "Savings Account" |

---

### AccountList

| Kind | Origin |
| --- | --- |
| **Object** | New |

The AccountList data model is used to hold information about the accounts that a party controls.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **account** | 1..n | [Account](#account) | Information relating to an account that a party controls. |

---

### AuthenticatorAttestationResponse

| Kind | Origin |
| --- | --- |
| **Object** | New |

The AuthenticatorAttestationResponse object is used to store information relating to a credential which a PISP has created on a user's device. It contains the following items of information.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **type** | 1 | [WebAuthenticationType](./enumerations.md#webauthenticationtype) | An enumeration which describes whether the information relates to a newly created credential or to the receipt of an existing credential. |
| **challenge** | 1 | [BinaryString](#reused-types-fspiop-ref-1) | The base64url encoded version of the cryptographic challenge sent from the relying party's server. |
| **origin** | 1 | string | The fully qualified origin of the requester which has been given by the client/browser to the authenticator. |
| **tokenBindingId** | 0..1 | [TokenBindingState](#tokenbindingstate) | An object describing the state of the token binding protocol for the communication with the relying party. |

---

### Challenge

| Kind | Origin |
| --- | --- |
| **Object** | New |

The Challenge object is used to hold a FIDO challenge and its associated signature.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **payload** | 1 | String | The value to be signed by the PISP |
| **signature** | 0..1 | [BinaryString](#reused-types-fspiop-ref-1)(256) | The signature produced by the application of the PISP's private key to the payload. |

---

### Credential

| Kind | Origin |
| --- | --- |
| **Object** | New |

The Credential object is used to store information about a challenge which is exchanged with an authentication service. The data model is as follows:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **credentialId** | 1 | [CorrelationId](#reused-types-fspiop-ref-1) | A unique identifier for the credential. |
| **credentialType** | 1 | [AuthenticationChannel](./enumerations.md#authorizationchanneltype) | The type of credential this is |
| **status** | 0..1 | [CredentialState](#credentialstate) | The current status of the credential. |
| **payload** | 1 | [PublicKeyCredential](#publickeycredential) \| [GenericCredential](#genericcredential) | A description of the credential and information which allows the recipient of the credential to test its veracity. |

**Conditional / Polymorphic Rules**
- The type of **payload** depends on the type of credential this is, as defined in the **credentialType** field:
- If **credentialType** is `FIDO`, **payload** has type [PublicKeyCredential](#publickeycredential).
- If **credentialType** is `GENERIC`, **payload** has type [GenericCredential](#genericcredential).

---

### GenericCredential

| Kind | Origin |
| --- | --- |
| **Object** | New |

The GenericCredential object stores the payload for a credential which is validated according to a comparison of the signature created from the challenge using a private key against the same challenge signed using a public key. Its content is as follows.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **publicKey** | 0..1 | [BinaryString32](#reused-types-fspiop-ref-1) | The public key to be used in checking the signature. Only required if the public key has not already been registered. |
| **signature** | 1 | [BinaryString32](#reused-types-fspiop-ref-1) | The signature to be checked against the public key. |

---

### Party

| Kind | Origin |
| --- | --- |
| **Object** | Extends [Ref. 1](../references.md) ([Party](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#party)) |

The following shows a proposed revision of the [Party](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#party) data element to support the additional information required to support PISP interactions. Only additional properties beyond [Ref. 1](../references.md) are listed below.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **accounts** | 0..1 | [AccountList](#accountlist) | A list of the accounts that the party has. |

---

### PublicKeyCredential

| Kind | Origin |
| --- | --- |
| **Object** | New |

The PublicKeyCredential object contains information about a credential created on a device by a PISP. It contains the following items of information.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **credentialId** | 1 | [CorrelationId](#reused-types-fspiop-ref-1) | An identifier for the credential |
| **attestationResponse** | 1 | [AuthenticatorAttestationResponse](#authenticatorattestationresponse) | Information about the credential that was set up on the user's device. |

---

### Quote

| Kind | Origin |
| --- | --- |
| **Object** | New |

The **Quote** object is used to collect the information on the terms of a transfer which a Payee DFSP returns as part of the positive response to a quotation. This information is forwarded to the PISP by the Payer DFSP so that the PISP's customer can make an informed consent to the transfer, and is forwarded to the authentication service (if one is used) to confirm the *bona fides* of the authorization received from the PISP.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **transferAmount** | 1 | [Money](#reused-types-fspiop-ref-1) | The amount that the sender's account will be debited |
| **payeeReceiveAmount** | 1 | [Money](#reused-types-fspiop-ref-1) | The amount of [Money](#reused-types-fspiop-ref-1) that the Payee should receive in the end-to-end transaction |
| **fees** | 0..1 | [Money](#reused-types-fspiop-ref-1) | The fees that the sender will pay as part of the transfer. |
| **expiration** | 0..1 | [DateTime](#reused-types-fspiop-ref-1) | Date and time until when the quotation is valid and can be honored when used in the subsequent transaction. |
| **transactionType** | 1 | [TransactionType](#reused-types-fspiop-ref-1) | Type of the transaction. |
| **note** | 0..1 | [Note](#reused-types-fspiop-ref-1) | Memo associated to the transaction, intended to the Payee. |
| **extensionList** | 0..1 | [ExtensionList](#reused-types-fspiop-ref-1) | Optional extension, specific to deployment. |

---

### Scope

| Kind | Origin |
| --- | --- |
| **Object** | New |

The Scope element contains an identifier defining, in the terms of a DFSP, an account on which access types can be requested or granted. It also defines the access types which are requested or granted.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **accountId** | 1 | [AccountAddress](#accountaddress) | The address of the account to which the PISP wishes to be permitted access, or is being granted access |
| **actions** | 1..n | [ScopeAction](#scopeaction) | The action that the PISP wants permission to take in relation to the customer's account, or that it has been granted in relation to the customer's account |
| **credential** | 0..1 | [Credential](#credential) | The credential which is to be applied to the scope. |
| **partyIdInfo** | 0..1 | [PartyIdInfo](#reused-types-fspiop-ref-1) | The identifier which the PISP should use to access the account. |

---

### TokenBindingState

| Kind | Origin |
| --- | --- |
| **Object** | New |

The **TokenBindingState** object describes the state of a token binding protocol for communication with a relying party for a public key credential. It contains the following items of information.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **status** | 1 | [TokenBindingStateStatus](./enumerations.md#tokenbindingstatestatus) | Denotes whether or not token binding has been used to negotiate with the relying party. |
| **id** | 1 | String | The base64url encoding of the token binding ID which was used for the communication. |

---

### Transaction

| Kind | Origin |
| --- | --- |
| **Object** | Extends [Ref. 1](../references.md) ([Transaction](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#transaction)) |

The **Transaction** type used in these definitions is as defined in [Transaction](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#transaction) of [Ref. 1](../references.md), but with extensions to include the additional information required for verification and consent in the PISP ecosystem. Only additional properties beyond [Ref. 1](../references.md) are listed below.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **transactionRequestId** | 1 | [CorrelationId](#reused-types-fspiop-ref-1) | ID of the transaction request which the PISP used to request the transfer |
| **payeeReceiveAmount** | 1 | [Money](#reused-types-fspiop-ref-1) | The amount of Money that the Payee should receive in the end-to-end transaction. |
| **customerCost** | 0..1 | [Money](#reused-types-fspiop-ref-1) | The charges that the customer will pay as part of the transaction. |
| **expiration** | 0..1 | [DateTime](#reused-types-fspiop-ref-1) | Date and time until when the quotation is valid and can be honored when used in the subsequent transaction. |

---

## Reused Types (FSPIOP Ref. 1)

The following types are used without modification from [Ref. 1](../references.md).

| Type | FSPIOP Ref. 1 Section | Notes |
| --- | --- | --- |
| **AuthenticationInfo** | [AuthenticationInfo](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#authenticationinfo) | |
| **BinaryString** | [BinaryString](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#binarystring) | |
| **BinaryString32** | [BinaryString32](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#binarystring32) | |
| **CorrelationId** | [CorrelationId element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#correlationid-element) | |
| **DateTime** | [DateTime](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#datetime) | |
| **ErrorInformation** | [ErrorInformation](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#errorinformation) | |
| **ExtensionList** | [ExtensionList](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#extensionlist) | |
| **FspId** | [FspId element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#fspid-element) | |
| **GeoCode** | [GeoCode](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#geocode) | |
| **ilpCondition** | [IlpCondition element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#ilpcondition-element) | |
| **Integer** | [Integer](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#integer) | |
| **Money** | [Money](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#money) | |
| **Note** | [Note element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#note-element) | |
| **PartyIdInfo** | [PartyIdInfo](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#partyidinfo) | |
| **TransactionType** | [TransactionType](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#transactiontype) | |
| **TransferState** | [TransferState element](https://docs.mojaloop.io/technical/api/fspiop/v1.1/api-definition.html#transferstate-element) | |
