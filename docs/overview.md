# PISP API Overview

> This section describes the content of the API which will be used by PISPs.

The content of the API falls into three sections:

1. **Account Linking** — manages the process for linking customer accounts and providing a general permission mechanism for PISPs to perform operations on those accounts. See [Account Linking Overview](./thirdparty-registration/overview.md).
2. **Transfer of Funds** — manages the PISP involvement in the transfer of funds, namely the PISP initiating a payment from the linked account, or the PISP initiating a transfer request into the PISP-linked account.
3. **Payee-Initiated Transaction Authorization** — describes how a Payer DFSP in a payee-initiated transaction can make use of a PISP to perform the transaction authorization.

---

## Participants

The API is used by the following different types of participant, as follows:

1. PISPs.
2. DFSPs who offer services to their customers which allow the customer to access their account via one or more PISPs.
3. FIDO authorization servers.
4. The Mojaloop switch.

Each resource in the API definition is accompanied by a definition of the type(s) of participant allowed to access it.

---

## Resources

The PISP API contains the following resources:

| Resource | Purpose | Used By |
| --- | --- | --- |
| [`services`](./thirdparty-registration/resources/01-services.md) | Identify PISP providers | **PISP**, **Switch** |
| [`tppAccountsRequest`](./thirdparty-registration/resources/02-tppAccountsRequest.md) | Account information authorization | **PISP** |
| [`tppAccounts`](./thirdparty-registration/resources/03-tppAccounts.md) | Account information | **PISP** |
| [`tppConsentRequests`](./thirdparty-registration/resources/04-tppConsentRequests.md) | Request a PISP consent | **PISP** |
| [`tppTransactionRequests`](./thirdparty-payment-initiation-service/resources/05-tppTransactionRequests.md) | PISP request for transaction or transaction request | **PISP** |
| [`tppConsents`](./thirdparty-registration/resources/05-tppConsents.md) | PISP consent | **DFSP** |
| [`tppAuthorizations`](./thirdparty-payment-initiation-service/resources/03-tppAuthorizations.md) | Request PISP transaction authorization | **DFSP** |
| [`tppTransfers`](./thirdparty-payment-initiation-service/resources/04-tppTransfers.md) | PISP transfer request | **DFSP** |
| [`tppVerifications`](./thirdparty-payment-initiation-service/resources/06-tppVerifications.md) | Centralized PISP authorization | **DFSP** |

---

## Related Documentation

- [Account Linking Overview](./thirdparty-registration/overview.md)
- [Element Definitions](./data-models/element-definitions.md)
- [Enumerations](./data-models/enumerations.md)
- [References](./references.md)
- [Revision History](./revision-history.md)
