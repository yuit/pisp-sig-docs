# Services (/services)

> The **services** resource is a new resource which enables a participant to query for other participants who offer a particular service. The requester will issue a **GET** request, specifying the type of service for which information is required as part of the query string. The switch will respond with a list of the current DFSPs in the scheme which are registered as providing that service.

## At a Glance

| Operation | Caller | Receiver | Purpose | Async Response |
| --- | --- | --- | --- | --- |
| `GET /services/{Type}` | **PISP** | **Switch** | Find out the names of the participants in a scheme which provide the service defined in {Type}. | `PUT /services/{Type}` or `PUT /services/{Type}/error` |
| `PUT /services/{Type}` | **Switch** | **PISP** | Inform the client of a successful result of the service information lookup. | — |
| `PUT /services/{Type}/error` | **Switch** | **PISP** | Inform the client that an error has occurred in fulfilling the request. | — |

---

## API Reference

### Requests

The **services** resource will support the following requests.

#### `GET /services/{Type}`

| Caller → Receiver | Callback | Error Callback |
| --- | --- | --- |
| **PISP** → **Switch** | `PUT /services/{Type}` | `PUT /services/{Type}/error` |

The HTTP request `GET /services/{Type}` is used to find out the names of the participants in a scheme which provide the type of service defined in the {Type} parameter. The {Type} parameter should specify a value from the [ServiceType](#433-servicetype) enumeration. If it does not, the request will be rejected with an error.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| **Type** | [ServiceType](#433-servicetype) | The type of service for which information is required. Should specify a value from the [ServiceType](#433-servicetype) enumeration; otherwise the request will be rejected with an error. |

---

### Callbacks

This section describes the callbacks that are used by the server for services provided by the resource **/services**.

#### `PUT /services/{Type}`

| Caller → Receiver |
| --- |
| **Switch** → **PISP** |

The callback `PUT /services/{Type}` is used to inform the client of a successful result of the service information lookup. The information is returned in the following form:

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **serviceProviders** | 1…n | [FspId](#421-fspid) | A list of the Ids of the participants who provide the service requested. |

---

#### `PUT /services/{Type}/error`

| Caller → Receiver |
| --- |
| **Switch** → **PISP** |

If the server encounters an error in fulfilling a request for a list of participants who provide a service, the error callback `PUT /services/{Type}/error` is used to inform the client that an error has occurred.

| Name | Cardinality | Type | Description |
| --- | --- | --- | --- |
| **errorInformation** | 1 | [ErrorInformation](#419-errorinformation) | Error code, category description. |
