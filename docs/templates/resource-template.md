<!--
Resource Documentation Template
Guidelines:
- Preserve original specification text, cardinalities, and type links; do not invent example payloads or extra sections.
- Keep Caller and Receiver in the "At a Glance" table and directly under each endpoint (do not repeat them in the Requests/Callbacks section headings).
- Only use inline code backticks around REST API calls (HTTP method + path).
- Omit the "Parameters" table if an endpoint has no parameters, and omit "Data Model" if the request body is empty.
-->

# <Resource Name> (/<resource-path>)

> <Original overview paragraph describing the resource.>

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `<METHOD> /<path>` | **<Caller>** | **<Receiver>** | <Purpose from the specification.> | `<Callback>` or `<Error Callback>` |
| `<CALLBACK_METHOD> /<path>` | **<Caller>** | **<Receiver>** | <Purpose of the success callback.> | — |
| `<CALLBACK_METHOD> /<path>/error` | **<Caller>** | **<Receiver>** | <Purpose of the error callback.> | — |

---

## API Reference

### Requests

The **<resource>** resource will support the following requests.

#### `<METHOD> /<path>`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **<Caller>** → **<Receiver>** | `<Callback>` | `<Error Callback>` |

<Original request description from the specification.>

**Parameters** *(omit if none)*

| Parameter | Type | Description |
| --- | --- | --- |
| **<Param>** | [<Type>](#anchor) | <Original parameter description.> |

**Data Model** *(omit if empty body)*

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **<fieldName>** | <1 \| 0…1 \| 1…n> | [<Type>](#anchor) | <Original field description.> |

---

### Callbacks

This section describes the callbacks that are used by the server for services provided by the resource **/<resource-path>**.

#### `<CALLBACK_METHOD> /<path>`

| Caller → Receiver |
| --- |
| **<Caller>** → **<Receiver>** |

<Original success callback description from the specification.>

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **<fieldName>** | <1 \| 0…1 \| 1…n> | [<Type>](#anchor) | <Original field description.> |

---

#### `<CALLBACK_METHOD> /<path>/error`

| Caller → Receiver |
| --- |
| **<Caller>** → **<Receiver>** |

<Original error callback description from the specification.>

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#anchor) | Error code, category description. |
