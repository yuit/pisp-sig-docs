# Account Linking Overview

> This section manages the process for linking customer accounts and providing a general permission mechanism for PISPs to perform operations on those accounts.

## At a Glance

| Stage | Purpose | Key Operations |
| --- | --- | --- |
| [1. Account Discovery with Consent](#1-account-discovery-with-consent) | Obtain customer permission via a signed challenge and retrieve the customer's account list. | [`POST /tppAccountsRequest`](./resources/02-tppAccountsRequest.md#post-tppaccountsrequest), [`GET /tppAccounts`](./resources/03-tppAccounts.md#get-tppaccountsaccountrequestidsignedchallenge) |
| [2. Consent](#2-consent) | Request, authorize out-of-band, confirm, and finalize account access permissions and identifiers. | [`POST /tppConsentRequests`](./resources/04-tppConsentRequests.md#post-tppconsentrequests), [`PUT /tppConsentRequests`](./resources/04-tppConsentRequests.md#put-tppconsentrequestsid), [`PATCH /tppConsentRequests`](./resources/04-tppConsentRequests.md#patch-tppconsentrequestsid), [`POST /tppConsents`](./resources/05-tppConsents.md#post-tppconsents) |
| [3. Credential Registration](#3-credential-registration) | Register a device keypair and challenge credentials for authorizing future transfer requests. | [`POST /tppConsents`](./resources/05-tppConsents.md#post-tppconsents), `POST /participants` |

---

## Account Linking Operations

The content of the account linking section consists of the following three operations:

1. Account Discovery with Consent
2. Consent
3. Credential Registration

### 1. Account Discovery with Consent

In this process, the PISP requests the customer's account information from the account provider, so that it can build with the customer a scope for this PISP linking request.

- The PISP requests permission from the customer to gain access to the customer's account information by making a request to the customer's account provider ([`POST /tppAccountsRequest`](./resources/02-tppAccountsRequest.md#post-tppaccountsrequest)). The provider creates a challenge, and the customer shows their consent by completing that challenge and providing it to the PISP.
- The PISP requests a list of accounts for a customer from the customer's account provider using the signed challenge as proof of consent ([`GET /tppAccounts`](./resources/03-tppAccounts.md#get-tppaccountsaccountrequestidsignedchallenge)). The account provider satisfies itself that association really was requested by their customer by validating the signed challenge. The account provider then provides the customer's account information to the PISP.

---

### 2. Consent

- The PISP then requests to the account provider an association with a customer account on behalf of the customer ([`POST /tppConsentRequests`](./resources/04-tppConsentRequests.md#post-tppconsentrequests)).
- The provider of the customer's account satisfies itself that association really was requested by their customer, and the customer has a chance to confirm or modify directly with the account providing DFSP the types of access and the accounts for which the PISP will have permission. The DFSP then notifies the PISP that the customer has authorized access, and provides a token which the PISP can use to continue the process. This part of the process is performed via direct communication between the PISP application and the DFSP via the customer, and does not use the API.
- The DFSP requests confirmation from the PISP that the DFSP's customer has confirmed with the PISP that they authorise the PISP to perform operations on their account ([`PUT /tppConsentRequests`](./resources/04-tppConsentRequests.md#put-tppconsentrequestsid)). Confirmation requires the PISP to provide the bearer token that the DFSP sent the PISP as confirmation of the successful completion of the out-of-band customer authorization described in the previous step ([`PATCH /tppConsentRequests`](./resources/04-tppConsentRequests.md#patch-tppconsentrequestsid)).
- The DFSP confirms to the PISP the accounts which it will allow the PISP to access and the access types available to the PISP on each account ([`POST /tppConsents`](./resources/05-tppConsents.md#post-tppconsents)). It also confirms the following items of information:
  - For each account to which the DFSP grants access, the Mojaloop identifier which the PISP should use in subsequent access requests to identify the account on which the operation should be performed.

---

### 3. Credential Registration

- For each association to be made, the PISP asks the user's handset to register a keypair to be used to confirm transfer requests in the future. The public key belonging to this keypair is returned to the DFSP, together with the account identifier provided by the DFSP.
- The PISP generates a challenge and builds credentials for that challenge before sending this to the DFSP for storing and reference.
- If the DFSP is not using a local authentication service to verify the challenges it uses to authenticate transfer requests, it asks the scheme's authentication service to register the public key and associate it with the account ID it provides ([`POST /tppConsents`](./resources/05-tppConsents.md#post-tppconsents)).
- The DFSP registers itself as the account holder for the consent against the Third Party Alias Oracle (`POST /participants`).

---

## Resources

| Resource | Purpose |
| --- | --- |
| [`/services`](./resources/01-services.md) | Identify PISP / third-party service providers |
| [`/tppAccountsRequest`](./resources/02-tppAccountsRequest.md) | Account information authorization |
| [`/tppAccounts`](./resources/03-tppAccounts.md) | Account information lookup |
| [`/tppConsentRequests`](./resources/04-tppConsentRequests.md) | Request a PISP consent |
| [`/tppConsents`](./resources/05-tppConsents.md) | PISP consent creation, updates, and revocation |

---

## Sequence Diagram

![Account Linking Sequence Diagram](../../diagrams/PISPAccountLinking_v2.0/PISPAccountLinking_v2.0.png)
