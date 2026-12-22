# Parties (/parties)

> The **parties** resource will be used by the PISP to identify a party to a transfer. This will be used by the PISP to identify the payee DFSP when it requests a transfer.
>
> The PISP will be permitted to issue a `PUT /parties` response. Although it does not own any transaction accounts, there are circumstances in which another party may want to pay a customer via their PISP identification: for instance, where the customer is at a merchant's premises and tells the merchant that they would like to pay via their PISP app. In these circumstances, the PISP will need to be able to confirm that it does act for the customer.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /parties` | **DFSP (optionally PISP)** | **DFSP / PISP** | Identify a party to a transfer. | `PUT /parties` |
| `PUT /parties` | **DFSP** | **DFSP / PISP** | Return party information in response to a party lookup. | — |

---

## API Reference

### Requests

The **parties** resource will support the following requests.

#### `GET /parties`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **DFSP (optionally PISP)** → **DFSP / PISP** | `PUT /parties` | — |

The `GET /parties` resource will use the same form as the resource described in Section 6.3.3.1 of Ref. 1 above.

---

### Callbacks

The **parties** resource will support the following callbacks.

#### `PUT /parties`

| Caller → Receiver |
| --- |
| **DFSP** → **DFSP / PISP** |

The `PUT /parties` resource will use the same form as the resource described in Section 6.3.4.1 of Ref. 1 above.

It should be noted, however, that the **Party** object returned from this resource has a different format from the **Party** object described in Section 7.4.11 of Ref. 1 above. The structure of this object is described in Section 3.2.1.29 below.
