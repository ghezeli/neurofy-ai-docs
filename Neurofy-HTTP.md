# Neurofy HTTP API

[Import the Postman collection](./Neurofy-HTTP.postman_collection.json) · [Request index](#request-index)

Internal reference for custom endpoints and active HTTP webhooks. Each wrapped webhook is listed under its client route. Standard platform CRUD, scheduled jobs and socket messages are outside this collection.

1. Set **base_url** to your server without a trailing slash. The routing service uses **routing_url** separately.
2. Use a private local environment for credentials. Set **access_token** to a bearer token without the prefix, or send **Sign in** with Company Admin email and password and copy the returned tokens to **access_token** and **refresh_token**. Replace both after refresh. Other modules can require different roles. Users in the Developers hierarchy cannot execute flows.
3. Replace example IDs, dates, file links and bodies before sending. Optional query fields are unchecked. Saved responses illustrate the contract.
4. Send requests individually. For a guarded operation set **confirm_request** to its exact Postman request name, then clear it after sending. This includes device reservation via GET. Avoid bulk runs. Use a test deployment for writes, delivery and schema changes.

Bearer auth is inherited unless overridden. Check 400 for input errors, 401 for sign-in, 403 for permissions and 404 for missing records. Errors may use errors[].message or error. Forwarding endpoints return the underlying HTTP status and body. A successful ingestion response alone does not confirm downstream processing.

The examples use Postman variables such as `{{asset_id}}`. Outside Postman, replace each placeholder with its value. The URLs show enabled query parameters. Expand an error below a request to see its sample response.

## Request index

- [Company API](#company-api) (26)
- [Dashboard](#dashboard) (14)
- [Alerts](#alerts) (7)
- [Devices and firmware](#devices-and-firmware) (14)
- [Events and telemetry](#events-and-telemetry) (4)
- [Company and application modules](#company-and-application-modules) (12)
- [Administration](#administration) (9)
- [Routing service](#routing-service) (2)

## Collection variables

| Variable | Example or initial value |
| --- | --- |
| `base_url` | `http://127.0.0.1:8055` |
| `routing_url` | `http://127.0.0.1:8300` |
| `access_token` | Set locally when needed |
| `refresh_token` | Set locally when needed |
| `email` | Set locally when needed |
| `password` | Set locally when needed |
| `device_token` | Set locally when needed |
| `confirm_request` | Set locally when needed |
| `start_date` | `2026-01-01` |
| `end_date` | `2026-01-07` |
| `mode` | `week` |
| `page` | `1` |
| `limit` | `10` |
| `collection` | `assets` |
| `device_id` | `demo-001` |
| `device_model_id` | `1` |
| `firmware_version` | `1.0.5` |
| `file` | `nlink_app` |
| `asset_id` | `42` |
| `alert_id` | `101` |
| `service_task_id` | `1` |
| `flow_id` | Set locally when needed |
| `user_id` | `00000000-0000-4000-8000-000000000001` |
| `event_type_id` | `1` |
| `region_id` | `1` |
| `yard_id` | `1` |
| `restroom_unit_id` | `1` |
| `restroom_trailer_id` | `1` |
| `service_truck_id` | `1` |
| `service_schedule_id` | `1` |
| `remote_url` | Set locally when needed |
| `remote_token` | Set locally when needed |

## Company API

Company Admin sign-in and company-scoped reads. Lists default to page 1 and 50 records, with a maximum of 100. History is newest first.

| Method | Path | Request |
| --- | --- | --- |
| POST | `/api/sign-in` | [Sign in](#sign-in) |
| POST | `/api/refresh` | [Refresh sign-in](#refresh-sign-in) |
| POST | `/api/sign-out` | [Sign out](#sign-out) |
| GET | `/api/assets` | [Assets](#assets) |
| GET | `/api/assets/{{asset_id}}` | [One asset](#one-asset) |
| GET | `/api/assets/{{asset_id}}/history` | [Asset history](#asset-history) |
| GET | `/api/regions` | [Regions](#regions) |
| GET | `/api/regions/{{region_id}}` | [One region](#one-region) |
| GET | `/api/yards` | [Yards](#yards) |
| GET | `/api/yards/{{yard_id}}` | [One yard](#one-yard) |
| GET | `/api/restroom-units` | [Restroom units](#restroom-units) |
| GET | `/api/restroom-units/{{restroom_unit_id}}` | [One restroom unit](#one-restroom-unit) |
| GET | `/api/restroom-units/{{restroom_unit_id}}/history` | [Restroom unit history](#restroom-unit-history) |
| GET | `/api/restroom-trailers` | [Restroom trailers](#restroom-trailers) |
| GET | `/api/restroom-trailers/{{restroom_trailer_id}}` | [One restroom trailer](#one-restroom-trailer) |
| GET | `/api/restroom-trailers/{{restroom_trailer_id}}/history` | [Restroom trailer history](#restroom-trailer-history) |
| GET | `/api/service-trucks` | [Service trucks](#service-trucks) |
| GET | `/api/service-trucks/{{service_truck_id}}` | [One service truck](#one-service-truck) |
| GET | `/api/service-trucks/{{service_truck_id}}/history` | [Service truck history](#service-truck-history) |
| GET | `/api/service-schedules` | [Service schedules](#service-schedules) |
| GET | `/api/service-schedules/{{service_schedule_id}}` | [One service schedule](#one-service-schedule) |
| GET | `/api/service-tasks` | [Service tasks](#service-tasks) |
| GET | `/api/service-tasks/{{service_task_id}}` | [One service task](#one-service-task) |
| GET | `/api/users` | [Users](#users) |
| GET | `/api/users/{{user_id}}` | [One user](#one-user) |
| GET | `/api/company-profile` | [Company profile](#company-profile) |

### Sign in

```http
POST {{base_url}}/api/sign-in
```

Sign in with a company admin email and password. Keep both returned tokens private.

Use the returned `data.access_token` for reads. Keep `data.refresh_token` private and use it only for refresh and sign-out. The expiry interval is in milliseconds.

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

**200 OK · Signed in. Use the access token for read requests.**

```json
{
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiJ9.example",
    "refresh_token": "your-new-refresh-token",
    "expires": 900000
  }
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "Email and password are required."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · The email or password was rejected. Check your credentials.</summary>

```json
{
  "errors": [
    {
      "message": "Email or password is incorrect."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Refresh sign-in

```http
POST {{base_url}}/api/refresh
```

Exchange a refresh token for new session tokens. Save the returned refresh token for the next request.

Send the current refresh token in the JSON body. Replace both stored tokens with the returned pair before continuing.

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "refresh_token": "{{refresh_token}}"
}
```

**200 OK · Session refreshed. Save the returned tokens.**

```json
{
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiJ9.example",
    "refresh_token": "your-new-refresh-token",
    "expires": 900000
  }
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "refresh_token is required."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in again."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Sign out

```http
POST {{base_url}}/api/sign-out
```

**Changes state.** Set confirm_request to `Sign out` to send.

Submit your refresh token to sign out. The response acknowledges the request; it does not confirm whether the supplied token was previously valid.

Send the refresh token for the session you want to end. Clear the saved credentials when `data.signed_out` is true.

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "refresh_token": "{{refresh_token}}"
}
```

**200 OK · Sign-out request completed.**

```json
{
  "data": {
    "signed_out": true
  }
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "refresh_token is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Assets

```http
GET {{base_url}}/api/assets?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Find the parent asset ID for detail and history requests. Combine status and type to narrow the results, for example to active service trucks.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |
| `status` | Query | Optional | Only return records with this status. Choices include active, in yard, decommissioned. Disabled in Postman. |
| `type` | Query | Optional | Only return records with this type. Choices include restroom_unit, restroom_trailer, service_truck. Disabled in Postman. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 42,
      "name": "Unit 042",
      "type": "restroom_unit",
      "status": "active",
      "ntag": "NT-0042",
      "location": {
        "type": "Point",
        "coordinates": [
          46.6753,
          24.7136
        ]
      },
      "yard": {
        "id": 3,
        "name": "Central yard"
      },
      "sort": 1
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One asset

```http
GET {{base_url}}/api/assets/{{asset_id}}
```

Read one record available to your account.

Use the asset ID from the assets list. Read the yard and tag here. GeoJSON point coordinates are ordered longitude, latitude.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `asset_id` | Path | Required | asset record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 42,
    "name": "Unit 042",
    "type": "restroom_unit",
    "status": "active",
    "ntag": "NT-0042",
    "location": {
      "type": "Point",
      "coordinates": [
        46.6753,
        24.7136
      ]
    },
    "yard": {
      "id": 3,
      "name": "Central yard"
    },
    "sort": 1
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Asset history

```http
GET {{base_url}}/api/assets/{{asset_id}}/history?page=1&limit=50
```

Every change made to that asset, newest first. Each entry has when it happened, the action, the record after the change, and the fields that changed.

Use the ID from the asset detail request. Compare `changes` with the `record` snapshot at `when`. Increase page to read older changes.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `asset_id` | Path | Required | asset record ID |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 901,
      "when": "2026-11-13T08:30:00Z",
      "action": "update",
      "record": {
        "id": 42,
        "name": "Unit 042",
        "type": "restroom_unit",
        "status": "active",
        "ntag": "NT-0042",
        "location": {
          "type": "Point",
          "coordinates": [
            46.6753,
            24.7136
          ]
        },
        "yard": 3,
        "sort": 1
      },
      "changes": {
        "status": "active"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Regions

```http
GET {{base_url}}/api/regions?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Find a region by name before looking up its details. Compare the returned IDs with the region linked on each yard.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 1,
      "name": "Central region",
      "status": "active",
      "sort": 1
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One region

```http
GET {{base_url}}/api/regions/{{region_id}}
```

Read one record available to your account.

Use the region ID from a yard or the regions list to check its name, status and display order.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `region_id` | Path | Required | region record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 1,
    "name": "Central region",
    "status": "active",
    "sort": 1
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Yards

```http
GET {{base_url}}/api/yards?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Find the yard associated with an asset. Each yard can include its region and geofence.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 3,
      "name": "Central yard",
      "status": "active",
      "sort": 1,
      "geofence": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              46.67,
              24.71
            ],
            [
              46.68,
              24.71
            ],
            [
              46.68,
              24.72
            ],
            [
              46.67,
              24.71
            ]
          ]
        ]
      },
      "region": {
        "id": 1,
        "name": "Central region"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One yard

```http
GET {{base_url}}/api/yards/{{yard_id}}
```

Read one record available to your account.

Use the yard ID from an asset to inspect the yard boundary and region. Allow for a missing geofence.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `yard_id` | Path | Required | yard record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 3,
    "name": "Central yard",
    "status": "active",
    "sort": 1,
    "geofence": {
      "type": "Polygon",
      "coordinates": [
        [
          [
            46.67,
            24.71
          ],
          [
            46.68,
            24.71
          ],
          [
            46.68,
            24.72
          ],
          [
            46.67,
            24.71
          ]
        ]
      ]
    },
    "region": {
      "id": 1,
      "name": "Central region"
    }
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Restroom units

```http
GET {{base_url}}/api/restroom-units?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Compare occupancy, battery and environmental readings across units. Check last_received_data_at before treating readings as current.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |
| `status` | Query | Optional | Filter by record status. Choices include active, inactive. Disabled in Postman. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 12,
      "status": "active",
      "asset": {
        "id": 42,
        "name": "Unit 042"
      },
      "battery": 85,
      "occupancy": 35,
      "humidity": 40,
      "temperature": 26,
      "tip_over": 0,
      "last_received_data_at": "2026-11-13T08:30:00Z"
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One restroom unit

```http
GET {{base_url}}/api/restroom-units/{{restroom_unit_id}}
```

Read one record available to your account.

Use the unit record ID. The linked asset identifies its parent. Inspect tip_over alongside the last received timestamp.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `restroom_unit_id` | Path | Required | restroom unit record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 12,
    "status": "active",
    "asset": {
      "id": 42,
      "name": "Unit 042"
    },
    "battery": 85,
    "occupancy": 35,
    "humidity": 40,
    "temperature": 26,
    "tip_over": 0,
    "last_received_data_at": "2026-11-13T08:30:00Z"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Restroom unit history

```http
GET {{base_url}}/api/restroom-units/{{restroom_unit_id}}/history?page=1&limit=50
```

Every change made to that restroom unit, newest first. Each entry has when it happened, the action, the record after the change, and the fields that changed.

Use the ID from the restroom unit detail request. Compare `changes` with the `record` snapshot at `when`. Increase page to read older changes.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `restroom_unit_id` | Path | Required | restroom unit record ID |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 901,
      "when": "2026-11-13T08:30:00Z",
      "action": "update",
      "record": {
        "id": 12,
        "status": "active",
        "asset": 42,
        "battery": 85,
        "occupancy": 35,
        "humidity": 40,
        "temperature": 26,
        "tip_over": 0,
        "last_received_data_at": "2026-11-13T08:30:00Z"
      },
      "changes": {
        "status": "active"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Restroom trailers

```http
GET {{base_url}}/api/restroom-trailers?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Review battery, occupancy and tank readings across trailers. Use the trailer ID for details or history.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |
| `status` | Query | Optional | Filter by record status. Choices include active, inactive. Disabled in Postman. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 7,
      "status": "active",
      "asset": {
        "id": 43,
        "name": "Trailer 007"
      },
      "battery": 92,
      "occupancy": 20,
      "humidity": 42,
      "temperature": 25,
      "fresh_water_tank": 80,
      "waste_water_tank": 25,
      "last_received_data_at": "2026-11-13T08:30:00Z"
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One restroom trailer

```http
GET {{base_url}}/api/restroom-trailers/{{restroom_trailer_id}}
```

Read one record available to your account.

Read fresh_water_tank and waste_water_tank alongside last_received_data_at to assess the age of the readings.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `restroom_trailer_id` | Path | Required | restroom trailer record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 7,
    "status": "active",
    "asset": {
      "id": 43,
      "name": "Trailer 007"
    },
    "battery": 92,
    "occupancy": 20,
    "humidity": 42,
    "temperature": 25,
    "fresh_water_tank": 80,
    "waste_water_tank": 25,
    "last_received_data_at": "2026-11-13T08:30:00Z"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Restroom trailer history

```http
GET {{base_url}}/api/restroom-trailers/{{restroom_trailer_id}}/history?page=1&limit=50
```

Every change made to that restroom trailer, newest first. Each entry has when it happened, the action, the record after the change, and the fields that changed.

Use the ID from the restroom trailer detail request. Compare `changes` with the `record` snapshot at `when`. Increase page to read older changes.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `restroom_trailer_id` | Path | Required | restroom trailer record ID |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 901,
      "when": "2026-11-13T08:30:00Z",
      "action": "update",
      "record": {
        "id": 7,
        "status": "active",
        "asset": 43,
        "battery": 92,
        "occupancy": 20,
        "humidity": 42,
        "temperature": 25,
        "fresh_water_tank": 80,
        "waste_water_tank": 25,
        "last_received_data_at": "2026-11-13T08:30:00Z"
      },
      "changes": {
        "status": "active"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Service trucks

```http
GET {{base_url}}/api/service-trucks?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Find a truck using search or the status filter and use its truck ID for detail and history. The asset link points to its parent record.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |
| `status` | Query | Optional | Filter by record status. Choices include active, inactive. Disabled in Postman. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 5,
      "status": "active",
      "asset": {
        "id": 44,
        "name": "Truck 005"
      },
      "working_hours_start": "08:00:00",
      "working_hours_end": "17:00:00",
      "speed": 40,
      "last_location": {
        "type": "Point",
        "coordinates": [
          46.6753,
          24.7136
        ]
      },
      "last_location_updated_at": "2026-11-13T08:30:00Z"
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One service truck

```http
GET {{base_url}}/api/service-trucks/{{service_truck_id}}
```

Read one record available to your account.

Check working hours, speed and last_location_updated_at before using the last known location.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `service_truck_id` | Path | Required | service truck record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 5,
    "status": "active",
    "asset": {
      "id": 44,
      "name": "Truck 005"
    },
    "working_hours_start": "08:00:00",
    "working_hours_end": "17:00:00",
    "speed": 40,
    "last_location": {
      "type": "Point",
      "coordinates": [
        46.6753,
        24.7136
      ]
    },
    "last_location_updated_at": "2026-11-13T08:30:00Z"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Service truck history

```http
GET {{base_url}}/api/service-trucks/{{service_truck_id}}/history?page=1&limit=50
```

Every change made to that service truck, newest first. Each entry has when it happened, the action, the record after the change, and the fields that changed.

Use the ID from the service truck detail request. Compare `changes` with the `record` snapshot at `when`. Increase page to read older changes.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `service_truck_id` | Path | Required | service truck record ID |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 901,
      "when": "2026-11-13T08:30:00Z",
      "action": "update",
      "record": {
        "id": 5,
        "status": "active",
        "asset": 44,
        "working_hours_start": "08:00:00",
        "working_hours_end": "17:00:00",
        "speed": 40,
        "last_location": {
          "type": "Point",
          "coordinates": [
            46.6753,
            24.7136
          ]
        },
        "last_location_updated_at": "2026-11-13T08:30:00Z"
      },
      "changes": {
        "status": "active"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Service schedules

```http
GET {{base_url}}/api/service-schedules?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Review recurrence rules and date ranges. Use service tasks to see individual scheduled visits.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 2,
      "title": "Morning cleaning",
      "status": "active",
      "type": "cleaning",
      "days_of_week": [
        "monday",
        "wednesday"
      ],
      "times_per_day": 1,
      "start_date": "2026-11-01",
      "end_date": "2026-11-30"
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One service schedule

```http
GET {{base_url}}/api/service-schedules/{{service_schedule_id}}
```

Read one record available to your account.

Read days_of_week and times_per_day together with the start and end dates to interpret the service frequency.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `service_schedule_id` | Path | Required | service schedule record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 2,
    "title": "Morning cleaning",
    "status": "active",
    "type": "cleaning",
    "days_of_week": [
      "monday",
      "wednesday"
    ],
    "times_per_day": 1,
    "start_date": "2026-11-01",
    "end_date": "2026-11-30"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Service tasks

```http
GET {{base_url}}/api/service-tasks?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Find individual visits and compare scheduled_for with performed_on. Use the task ID for details and technician attachments.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": 108,
      "status": "scheduled",
      "type": "cleaning",
      "scheduled_for": "2026-11-14",
      "performed_on": null,
      "note": "Morning visit",
      "technician_note": null,
      "service_duration": null,
      "asset": {
        "id": 42,
        "name": "Unit 042"
      },
      "truck": {
        "id": 44,
        "name": "Truck 005"
      }
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One service task

```http
GET {{base_url}}/api/service-tasks/{{service_task_id}}
```

Read one record available to your account.

Inspect the assigned truck, asset, service duration and technician note. An empty performed_on means no performance time is recorded.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `service_task_id` | Path | Required | service task record ID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": 108,
    "status": "scheduled",
    "type": "cleaning",
    "scheduled_for": "2026-11-14",
    "performed_on": null,
    "note": "Morning visit",
    "technician_note": null,
    "service_duration": null,
    "asset": {
      "id": 42,
      "name": "Unit 042"
    },
    "truck": {
      "id": 44,
      "name": "Truck 005"
    }
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Users

```http
GET {{base_url}}/api/users?page=1&limit=50
```

Read a page of records available to your account. An empty data array means no records match this page.

Locate a company user and copy the returned UUID for the detail request.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `search` | Query | Optional | Search for matching text. Disabled in Postman. |
| `page` | Query | Optional | Page number, starting at 1. |
| `limit` | Query | Optional | Number of records per page, from 1 to 100. |

**200 OK · Records found**

```json
{
  "data": [
    {
      "id": "b3ad6810-9924-4ea1-a81a-384ead284e09",
      "first_name": "Sara",
      "last_name": "Ali",
      "email": "sara@company.example",
      "title": "Operations manager",
      "mobile": "+966500000000",
      "status": "active"
    }
  ]
}
```

**200 OK · No records on this page**

```json
{
  "data": []
}
```

<details>
<summary>400 Bad Request · An input is missing or invalid. Correct the request and try again.</summary>

```json
{
  "errors": [
    {
      "message": "limit cannot be greater than 100."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### One user

```http
GET {{base_url}}/api/users/{{user_id}}
```

Read one record available to your account.

Use the user UUID to retrieve contact details, job title and account status.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `user_id` | Path | Required | User UUID |

**200 OK · The requested record.**

```json
{
  "data": {
    "id": "b3ad6810-9924-4ea1-a81a-384ead284e09",
    "first_name": "Sara",
    "last_name": "Ali",
    "email": "sara@company.example",
    "title": "Operations manager",
    "mobile": "+966500000000",
    "status": "active"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>404 Not Found · The record does not exist or is not available to your account. Check the record id.</summary>

```json
{
  "errors": [
    {
      "message": "Not found."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

### Company profile

```http
GET {{base_url}}/api/company-profile
```

Read one record available to your account.

The caller’s account selects the profile. Read measurement units and notification thresholds here before interpreting asset readings.

**Authentication**

Send `Authorization: Bearer {{access_token}}` for a Company Admin.

**200 OK · The requested record.**

```json
{
  "data": {
    "name": "Example Services",
    "email": "hello@company.example",
    "phone": "+966110000000",
    "address": "Riyadh",
    "Postal_code": "12345",
    "status": "active",
    "enable_notifications": true,
    "temperature_notifications": true,
    "temperature_min": 20,
    "temperature_max": 20,
    "location_change_notification": true,
    "location_change_radius": 20,
    "battery_notification": true,
    "battery_low": 20,
    "battery_critical": 20,
    "portable_restroom_notification": true,
    "overutilized_limit": 20,
    "underutilized_limit": 20,
    "trailer_restroom_notification": true,
    "trailer_overutilized_limit": 20,
    "trailer_underutilized_limit": 20,
    "distance_unit": "meter",
    "temperature_unit": "celsius"
  }
}
```

<details>
<summary>400 Bad Request · The account is not assigned to a company. Ask your account administrator to check the account.</summary>

```json
{
  "errors": [
    {
      "message": "Your account is not assigned to a company."
    }
  ]
}
```

</details>

<details>
<summary>401 Unauthorized · Sign-in is required or the supplied credentials or token were rejected. Sign in again.</summary>

```json
{
  "errors": [
    {
      "message": "Sign in is required."
    }
  ]
}
```

</details>

<details>
<summary>403 Forbidden · The account is not allowed to make this request. A company admin account with access to these records is required.</summary>

```json
{
  "errors": [
    {
      "message": "A company admin account is required."
    }
  ]
}
```

</details>

<details>
<summary>500 Internal Server Error · The server could not complete the request. Retry later; contact support if it continues.</summary>

```json
{
  "errors": [
    {
      "message": "Request failed."
    }
  ]
}
```

</details>

[Back to Company API](#company-api)

## Dashboard

Read metrics with the signed-in user’s visibility. Use ISO dates for date ranges.

| Method | Path | Request |
| --- | --- | --- |
| GET | `/dashboard/assets/list/assets-requiring-attention` | [Assets Requiring Attention](#assets-requiring-attention) |
| GET | `/dashboard/alerts/kpis/active` | [Active Alerts KPIs](#active-alerts-kpis) |
| GET | `/dashboard/list/recent-activity` | [Recent Activity](#recent-activity) |
| GET | `/dashboard/service/kpis/executive-overview` | [Key Metrics - Executive Overview](#key-metrics---executive-overview) |
| GET | `/dashboard/service/chart/services-breakdown` | [Service Breakdown - Services Breakdown](#service-breakdown---services-breakdown) |
| GET | `/dashboard/service/chart/services-trend` | [Services Trend - Services Trend](#services-trend---services-trend) |
| GET | `/dashboard/service/list/truck-performance` | [Service Truck Performance - Truck Performance](#service-truck-performance---truck-performance) |
| GET | `/dashboard/service/list/recent-confirmations` | [Recent Service Confirmations - Recent Confirmations](#recent-service-confirmations---recent-confirmations) |
| GET | `/dashboard/service/list/assets-requiring-service` | [Assets Requiring Service - Assets Requiring Service](#assets-requiring-service---assets-requiring-service) |
| GET | `/dashboard/assets/kpis/overview` | [Key Metrics - Asset Monitoring](#key-metrics---asset-monitoring) |
| GET | `/dashboard/assets/chart/assets-by-region` | [Assets By Region](#assets-by-region) |
| GET | `/dashboard/assets/chart/assets-by-attention` | [Assets By Attention](#assets-by-attention) |
| GET | `/dashboard/assets/chart/region-distribution` | [Region Distribution](#region-distribution) |
| GET | `/dashboard/assets/list/needs-attention` | [Needs Attention](#needs-attention) |

### Assets Requiring Attention

```http
GET {{base_url}}/dashboard/assets/list/assets-requiring-attention
```

One row per unresolved alert, newest first. Asset fields identify the parent asset, including for restroom unit, restroom trailer, and service truck alerts. Company Admin sees its own company. Support Admin sees all companies.

Use alert_id for an alert action and asset_id for the asset detail. Multiple alerts can refer to the same asset.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "asset_id": 42,
      "alert_id": 101,
      "asset_name": "Unit 42",
      "asset_type": "restroom_unit",
      "event_type_title": "Battery low",
      "alert_date_created": "2026-11-18T08:00:00.000Z",
      "alert_severity": "attention",
      "alert_status": "open"
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Active Alerts KPIs

```http
GET {{base_url}}/dashboard/alerts/kpis/active
```

Counts open alerts by event type key and alert severity. Rows contain the event type title, count, and severity. Company Admin sees its own company and Support Admin sees across companies.

Use alert_count for the size of each group. A single asset can contribute several open alerts.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "alert_title": "Asset reports low battery",
      "alert_count": 2,
      "alert_severity": "attention"
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Recent Activity

```http
GET {{base_url}}/dashboard/list/recent-activity
```

Returns recent events newest first with creation date, event type title, and description.

The feed contains at most 50 events. Use date_created as the event time and allow for a missing event type title.

**Webhook**

Dashboard: Recent Activity (f1a3c5e7-9b2d-4f6a-8c0e-1a3b5d7f9e2c)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "date_created": "2026-11-19T10:00:00.000Z",
      "event_type_title": "Service completed",
      "description": "Unit 42 serviced"
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Key Metrics - Executive Overview

```http
GET {{base_url}}/dashboard/service/kpis/executive-overview?start_date={{start_date}}&end_date={{end_date}}
```

Merged KPIs for Executive Overview + Service Confirmation.

Serviced and missed tasks are counted by scheduled_for. Completed includes delayed tasks whose scheduled_for or performed_on is in range. On-time rate divides serviced tasks scheduled in the range by all tasks scheduled in the range regardless of status.

assets_in_alert: current count of distinct parent assets with at least one alert whose status is not resolved (including dismissed or unset status). Alerts on assets, restroom_units, restroom_trailers, and service_trucks count toward the parent asset. Multiple alerts on a parent and/or its subrecords count once. Only caller-visible alerts, events, and assets contribute. Unlinked/deleted records and other event collections do not contribute.

start_date and end_date remain required for the existing range KPIs. assets_in_alert is a current snapshot and is not filtered by these dates.

Local verification (2026-11-18): passed through real Company Admin and Support Admin HTTP logins, including parent/subrecord deduplication, company isolation, resolving/reopening alerts, and anonymous rejection. Details: docs/implementation/dashboard-api-handoff.md.

Supply both dates. The assets_in_alert count reflects current unresolved alerts even when the selected service period is historical.

**Webhook**

Dashboard: Service KPI Executive Overview (e8f4a1b2-3c5d-4e6f-9a0b-1c2d3e4f5a6b)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `start_date` | Query | Required | Start date (YYYY-MM-DD) |
| `end_date` | Query | Required | End date (YYYY-MM-DD) |

**200 OK · Success**

```json
{
  "data": {
    "services_completed": 14,
    "services_missed": 4,
    "services_scheduled": 9,
    "services_scheduled_total": 42,
    "services_on_time_rate": 0.4,
    "services_compliance": 66.67,
    "service_trucks_total": 5,
    "assets_requiring_services": 2,
    "devices_online": 45,
    "devices_offline": 5,
    "devices_online_rate": 90,
    "devices_offline_rate": 10,
    "assets_in_alert": 3
  }
}
```

[Back to Dashboard](#dashboard)

### Service Breakdown - Services Breakdown

```http
GET {{base_url}}/dashboard/service/chart/services-breakdown?start_date={{start_date}}&end_date={{end_date}}
```

Requires start_date and end_date. Returns counts for completed, missed, delayed and extra service tasks. Repair issues are counted separately and may overlap a status count.

Use the individual counters for a breakdown. Adding service_issues to the status totals can count the same task twice.

**Webhook**

Dashboard: Service Chart Services Breakdown (8c1d2e3f-4a5b-4c6d-8e9f-0a1b2c3d4e5f)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `start_date` | Query | Required | Start date (YYYY-MM-DD) |
| `end_date` | Query | Required | End date (YYYY-MM-DD) |

**200 OK · Success**

```json
{
  "data": {
    "completed": 16,
    "missed": 2,
    "delayed": 4,
    "extra_service": 7,
    "service_issues": 2
  }
}
```

[Back to Dashboard](#dashboard)

### Services Trend - Services Trend

```http
GET {{base_url}}/dashboard/service/chart/services-trend?start_date={{start_date}}&end_date={{end_date}}&mode={{mode}}
```

Select mode=week for daily buckets, month for weekly buckets, year for monthly buckets, or years for yearly buckets.

Supply both dates and mode. Match series by the period field when comparing completed and missed tasks.

**Webhook**

Dashboard: Service Chart Services Trend (2a4b6c8d-0e1f-4a2b-8c3d-5e6f708192a3)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `start_date` | Query | Required | Start date (YYYY-MM-DD) |
| `end_date` | Query | Required | End date (YYYY-MM-DD) |
| `mode` | Query | Required | week, month, year or years |

**200 OK · Success**

```json
{
  "data": {
    "completed": [
      {
        "period": "2026-07-01",
        "count": 5
      }
    ],
    "missed": [
      {
        "period": "2026-07-01",
        "count": 1
      }
    ]
  }
}
```

[Back to Dashboard](#dashboard)

### Service Truck Performance - Truck Performance

```http
GET {{base_url}}/dashboard/service/list/truck-performance?page={{page}}&limit={{limit}}&start_date={{start_date}}&end_date={{end_date}}
```

Aggregates tasks by truck. Optional start_date and end_date include tasks scheduled or performed in the period before grouping and pagination. Use YYYY-MM-DD. Both bounds are inclusive and either can be supplied alone. Without dates, the request covers all time.

Each row summarizes one truck. Use truck_id to look up that vehicle and meta.total to size the paginated results.

**Webhook**

Dashboard: Service List Truck Performance (316c7d8e-9f01-4123-d3e4-5f60718293a4)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `page` | Query | Optional | Page starting at 1 |
| `limit` | Query | Optional | Rows per page |
| `start_date` | Query | Optional | Start date (YYYY-MM-DD) |
| `end_date` | Query | Optional | End date (YYYY-MM-DD) |

**200 OK · Success**

```json
{
  "data": [
    {
      "truck_id": 11,
      "truck": "Truck 1 - yellow",
      "on_time": 15,
      "delayed": 1,
      "scheduled": 3,
      "compliance": 78.95
    }
  ],
  "meta": {
    "page": 1,
    "limit": 25,
    "total": 1
  }
}
```

[Back to Dashboard](#dashboard)

### Recent Service Confirmations - Recent Confirmations

```http
GET {{base_url}}/dashboard/service/list/recent-confirmations?page={{page}}&limit={{limit}}&start_date={{start_date}}&end_date={{end_date}}
```

Lists serviced tasks. Optional start_date and end_date filter performed_on before pagination. Use YYYY-MM-DD. Both bounds are inclusive and either can be supplied alone. Without dates, the request covers all time.

Use each row’s id to open the corresponding service task. The asset_id identifies the serviced asset.

**Webhook**

Dashboard: Service List Recent Confirmations (86b12345-6789-4678-2839-a4b5c6d7e8f9)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `page` | Query | Optional | Page starting at 1 |
| `limit` | Query | Optional | Rows per page |
| `start_date` | Query | Optional | Start date (YYYY-MM-DD) |
| `end_date` | Query | Optional | End date (YYYY-MM-DD) |

**200 OK · Success**

```json
{
  "data": [
    {
      "id": 101,
      "asset_id": 21,
      "asset": "Asset 01",
      "performed_on": "2026-07-12T09:30:00",
      "action": "serviced",
      "truck_id": 11,
      "truck": "Truck 1 - yellow"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 25,
    "total": 1
  }
}
```

[Back to Dashboard](#dashboard)

### Assets Requiring Service - Assets Requiring Service

```http
GET {{base_url}}/dashboard/service/list/assets-requiring-service?start_date={{start_date}}&end_date={{end_date}}&page={{page}}&limit={{limit}}
```

Lists unserviced tasks linked to an asset. Optional inclusive dates filter scheduled_for. Defaults to page 1 and 25 rows, capped at 100. meta.total counts matching tasks.

A task ID identifies a visit. Keep separate visits for the same asset when building a work list.

**Webhook**

Dashboard: Service List Assets Requiring Service (d106789a-bcde-4123-7d8e-f90a1b2c3d4e)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `start_date` | Query | Optional | Start date (YYYY-MM-DD) |
| `end_date` | Query | Optional | End date (YYYY-MM-DD) |
| `page` | Query | Optional | Page starting at 1 |
| `limit` | Query | Optional | Rows per page |

**200 OK · Success**

```json
{
  "data": [
    {
      "id": 201,
      "asset_id": 21,
      "asset": "Asset 01",
      "scheduled_for": "2026-07-12",
      "performed_on": null,
      "status": "scheduled"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 25,
    "total": 1
  }
}
```

[Back to Dashboard](#dashboard)

### Key Metrics - Asset Monitoring

```http
GET {{base_url}}/dashboard/assets/kpis/overview?start_date={{start_date}}&end_date={{end_date}}
```

Asset Monitoring key metrics. Required query: start_date and end_date. Returns active and in-yard counts plus alert health counts. healthy_assets is the number of parent assets with no unresolved alert; critical_assets is the number with at least one unresolved critical alert; attention_assets is the number with at least one unresolved attention alert. Parent assets and restroom unit, restroom trailer, or service truck subrecords count as one asset. Multiple alerts count once. Unresolved means status is not resolved, including null status. Counts use caller-visible records.

An asset can have both critical and attention alerts. Avoid adding those counts to estimate distinct affected assets.

**Webhook**

Dashboard: Assets KPI Overview (e21789ab-c0d1-4e2f-8a3b-4c5d6e7f8091)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `start_date` | Query | Required | Start date (YYYY-MM-DD) |
| `end_date` | Query | Required | End date (YYYY-MM-DD) |

**200 OK · Success**

```json
{
  "data": {
    "assets_active": 112,
    "assets_in_yard": 4,
    "healthy_assets": 100,
    "critical_assets": 8,
    "attention_assets": 4
  }
}
```

[Back to Dashboard](#dashboard)

### Assets By Region

```http
GET {{base_url}}/dashboard/assets/chart/assets-by-region
```

Groups parent assets by the region of their assigned yard. This is a current distribution and has no request body or query parameters. Assets without a yard region are excluded. Response data rows contain asset_count, region_title, and region_id.

Join rows to the regions list by region_id. The sum excludes assets with no assigned region.

**Webhook**

Dashboard: Assets By Region (b4c6d8e0-1f2a-4b3c-9d5e-6f708192a3b4)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "asset_count": 42,
      "region_title": "North",
      "region_id": 1
    },
    {
      "asset_count": 27,
      "region_title": "South",
      "region_id": 2
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Assets By Attention

```http
GET {{base_url}}/dashboard/assets/chart/assets-by-attention
```

Counts distinct parent assets with unresolved alerts, grouped by alert severity. Only alerts raised on assets, restroom units, restroom trailers, or service trucks contribute. Each parent asset counts once per severity. Returns data rows with attention (critical or attention) and asset_count.

Use Needs Attention for the asset IDs behind each severity count.

**Webhook**

Dashboard: Assets By Attention (d7e9f1a2-3b4c-5d6e-7f80-9123a4b5c6d7)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "attention": "critical",
      "asset_count": 8
    },
    {
      "attention": "attention",
      "asset_count": 4
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Region Distribution

```http
GET {{base_url}}/dashboard/assets/chart/region-distribution
```

Shows restroom unit and restroom trailer distribution by region. Each row includes in-yard counts (status is exactly in yard) and total counts. Assets without a region are excluded.

Compare each in-yard count with the total for that same asset type and region.

**Webhook**

Dashboard: Region Distribution (f7a8b9c0-d1e2-4f3a-5b6c-7d8e9f012345)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "region_title": "North",
      "region_id": 1,
      "restroom_units_in_yard": 12,
      "restroom_trailers_in_yard": 3,
      "restroom_units_total": 18,
      "restroom_trailers_total": 5
    }
  ]
}
```

[Back to Dashboard](#dashboard)

### Needs Attention

```http
GET {{base_url}}/dashboard/assets/list/needs-attention
```

Returns each parent asset with an unresolved critical or attention alert, grouped by attention severity. Each asset includes its id, title, type, and location.

Use asset_id to open the parent asset. Use Assets Requiring Attention when you need individual alert IDs.

**Webhook**

Dashboard: Needs Attention (e8f0a2b4-3c5d-6e7f-8091-a2b3c4d5e6f8)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "attention": "critical",
      "assets": [
        {
          "asset_id": 42,
          "asset_title": "Unit 42",
          "asset_type": "restroom_unit",
          "location": "North yard"
        }
      ]
    },
    {
      "attention": "attention",
      "assets": []
    }
  ]
}
```

[Back to Dashboard](#dashboard)

## Alerts

Reads are company scoped except for Support Admin. Actions require a positive alert ID and permission to read and update it.

| Method | Path | Request |
| --- | --- | --- |
| POST | `/alerts/{{alert_id}}/open` | [Open alert](#open-alert) |
| POST | `/alerts/{{alert_id}}/acknowledge` | [Acknowledge alert](#acknowledge-alert) |
| POST | `/alerts/{{alert_id}}/in-progress` | [In progress alert](#in-progress-alert) |
| POST | `/alerts/{{alert_id}}/resolve` | [Resolve alert](#resolve-alert) |
| POST | `/alerts/{{alert_id}}/dismiss` | [Dismiss alert](#dismiss-alert) |
| GET | `/alerts/asset-required-attention` | [List unresolved asset alerts](#list-unresolved-asset-alerts) |
| GET | `/alerts/counts/by-event-type` | [Count unresolved alerts](#count-unresolved-alerts) |

### Open alert

```http
POST {{base_url}}/alerts/{{alert_id}}/open
```

**Changes state.** Set confirm_request to `Open alert` to send.

Sets status to open. Send only the path ID. The result includes id, status, resolved_by and resolved_at.

Use this action to put an alert back in the open queue. Check the returned status before updating the display.

**Webhook**

Alert: Open (b8de1c13-5400-4283-888a-8988314fbeb6)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `alert_id` | Path | Required | Positive alert ID |

Send this request without a body.

<details>
<summary>400 Bad Request · Invalid ID</summary>

```json
{
  "error": "A positive alert id is required."
}
```

</details>

[Back to Alerts](#alerts)

### Acknowledge alert

```http
POST {{base_url}}/alerts/{{alert_id}}/acknowledge
```

**Changes state.** Set confirm_request to `Acknowledge alert` to send.

Sets status to acknowledged. Send only the path ID. The result includes id, status, resolved_by and resolved_at.

Use when an operator has seen the alert. It remains unresolved and can still appear in attention lists.

**Webhook**

Alert: Acknowledge (b9f06f7a-7808-4127-ab04-21b66336a297)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `alert_id` | Path | Required | Positive alert ID |

Send this request without a body.

<details>
<summary>400 Bad Request · Invalid ID</summary>

```json
{
  "error": "A positive alert id is required."
}
```

</details>

[Back to Alerts](#alerts)

### In progress alert

```http
POST {{base_url}}/alerts/{{alert_id}}/in-progress
```

**Changes state.** Set confirm_request to `In progress alert` to send.

Sets status to in_progress. Send only the path ID. The result includes id, status, resolved_by and resolved_at.

Use when work begins. The stored status uses an underscore in `in_progress`.

**Webhook**

Alert: In Progress (9b780f9a-da52-4c7b-8c0b-93fa62a887b7)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `alert_id` | Path | Required | Positive alert ID |

Send this request without a body.

<details>
<summary>400 Bad Request · Invalid ID</summary>

```json
{
  "error": "A positive alert id is required."
}
```

</details>

[Back to Alerts](#alerts)

### Resolve alert

```http
POST {{base_url}}/alerts/{{alert_id}}/resolve
```

**Changes state.** Set confirm_request to `Resolve alert` to send.

Sets status to resolved. Records the signed-in user as resolved_by. Send only the path ID. The result includes id, status, resolved_by and resolved_at.

The signed-in user becomes the resolver. A resolved alert drops out of unresolved alert counts.

**Webhook**

Alert: Resolve (ac938fea-9a99-4664-9a48-1d6f33b13866)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `alert_id` | Path | Required | Positive alert ID |

Send this request without a body.

<details>
<summary>400 Bad Request · Invalid ID</summary>

```json
{
  "error": "A positive alert id is required."
}
```

</details>

[Back to Alerts](#alerts)

### Dismiss alert

```http
POST {{base_url}}/alerts/{{alert_id}}/dismiss
```

**Changes state.** Set confirm_request to `Dismiss alert` to send.

Sets status to dismissed. Send only the path ID. The result includes id, status, resolved_by and resolved_at.

Dismissed alerts still satisfy lists that exclude only resolved alerts.

**Webhook**

Alert: Dismiss (6c942817-7d1e-4ce1-848d-5a60d06ee095)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `alert_id` | Path | Required | Positive alert ID |

Send this request without a body.

<details>
<summary>400 Bad Request · Invalid ID</summary>

```json
{
  "error": "A positive alert id is required."
}
```

</details>

[Back to Alerts](#alerts)

### List unresolved asset alerts

```http
GET {{base_url}}/alerts/asset-required-attention
```

Newest first. Returns alert rows with event_collection, event_item_id and event_type for parent assets, restroom units, trailers and trucks.

Use the pair event_collection and event_item_id to identify the target. For a secondary record, follow its asset link to the parent.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": []
}
```

[Back to Alerts](#alerts)

### Count unresolved alerts

```http
GET {{base_url}}/alerts/counts/by-event-type
```

Groups alerts whose status differs from resolved by event type.

Each count represents alert records. Group by the numeric event_type ID when matching these rows to event data.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": [
    {
      "event_type": 3,
      "count": 2
    }
  ]
}
```

[Back to Alerts](#alerts)

## Devices and firmware

Use the public device identifier for device_id. Device and model database keys are separate. Downloads return binary attachments. Builder and ESP requests use an authorized service or operator token.

| Method | Path | Request |
| --- | --- | --- |
| POST | `/device/submit-new-firmware-version` | [Submit firmware build](#submit-firmware-build) |
| POST | `/device/device-model-built` | [Report model firmware build](#report-model-firmware-build) |
| POST | `/device/config-built` | [Report device configuration build](#report-device-configuration-build) |
| POST | `/device/company-assigned` | [Update assigned device links](#update-assigned-device-links) |
| PATCH | `/device/notify-firmware-builder-operation-failure` | [Report firmware operation failure](#report-firmware-operation-failure) |
| GET | `/device/get-latest-installable-version` | [Find latest installable firmware](#find-latest-installable-firmware) |
| GET | `/device/get-device-id` | [Reserve a device](#reserve-a-device) |
| GET | `/device/download-file` | [Download firmware as device](#download-firmware-as-device) |
| GET | `/device/esp-tool-download-file` | [Download ESP installation file](#download-esp-installation-file) |
| POST | `/device/confirm-install` | [Confirm installation as device](#confirm-installation-as-device) |
| POST | `/device/esp-tool-confirm-install` | [Confirm installation as ESP operator](#confirm-installation-as-esp-operator) |
| POST | `/device/connect-to-asset` | [Activate device on asset](#activate-device-on-asset) |
| POST | `/device/send-to-manufacture` | [Email manufacturing archive](#email-manufacturing-archive) |
| GET | `/device/service-task-file` | [Download technician file](#download-technician-file) |

### Submit firmware build

```http
POST {{base_url}}/device/submit-new-firmware-version
```

**Changes state.** Set confirm_request to `Submit firmware build` to send.

Selects the first model by ID matching type (alias device_model_type). Use a Git repository URL and three numeric version segments of 1–3 digits each. Starts the model build and forwards the build response. Missing type or invalid input fails validation. An unknown model returns 404.

Check for an existing version before retrying. Submission starts work. The builder reports the resulting files through the build callbacks.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "type": "nlink",
  "git_url": "https://example.org/team/firmware.git",
  "firmware_version": "{{firmware_version}}"
}
```

[Back to Devices and firmware](#devices-and-firmware)

### Report model firmware build

```http
POST {{base_url}}/device/device-model-built
```

**Changes state.** Set confirm_request to `Report model firmware build` to send.

Builder callback. device_model_id is the model name as a string. Supply firmware_version as a string and file URLs as extra string fields. Keys are lowercased and gain _file_link if missing. Updates matching versions.

Submit shared firmware files here. A field such as nlink_app_file_link becomes the download key nlink_app.

**Webhook**

Devices: Recieve Build Firmware For Built Device Model (6e854bd0-2a11-48a4-9a2a-3f90694a4494)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "device_model_id": "nlink",
  "firmware_version": "{{firmware_version}}",
  "nlink_app_file_link": "https://files.example.org/app.bin"
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Report device configuration build

```http
POST {{base_url}}/device/config-built
```

**Changes state.** Set confirm_request to `Report device configuration build` to send.

Builder callback. All four fields must be strings. Updates the matching device version with its configuration files.

Use the same firmware version as the model build. Keep the two device-specific configuration links separate from the model binaries.

**Webhook**

Devices: Recieve Build Config For Built Device (d810cbb5-62f4-4826-982b-7e1b70160489)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "device_id": "{{device_id}}",
  "firmware_version": "{{firmware_version}}",
  "config1_file_link": "https://files.example.org/config1.bin",
  "config2_file_link": "https://files.example.org/config2.bin"
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Update assigned device links

```http
POST {{base_url}}/device/company-assigned
```

**Changes state.** Set confirm_request to `Update assigned device links` to send.

Replaces configuration links after assignment. Send an endnodes array (alias endpoints) with one entry per device.

Send only the devices whose links changed. Use the public device identifier within each entry.

**Webhook**

Devices: Handle Device Config Link Changed (abd4f2c2-af29-40f9-8572-2c5c5cc81378)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "endnodes": [
    {
      "device_id": "{{device_id}}",
      "config1_file_link": "https://files.example.org/config1.bin",
      "config2_file_link": "https://files.example.org/config2.bin"
    }
  ]
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Report firmware operation failure

```http
PATCH {{base_url}}/device/notify-firmware-builder-operation-failure
```

**Changes state.** Set confirm_request to `Report firmware operation failure` to send.

Use build_device or assign_device with device_id. For build_device_model replace device_id with device_model_id (database key). Include firmware_version and error in data. Build failures mark a building version build_failed. Assignment failures increment its assignment error count. An unknown operation or missing version fails validation.

Each accepted report increments a counter. Check whether an earlier attempt succeeded before resending.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "operation": "build_device",
  "data": {
    "device_id": "{{device_id}}",
    "firmware_version": "{{firmware_version}}",
    "error": "Build timed out"
  }
}
```

**200 OK · Success**

```text
OK
```

[Back to Devices and firmware](#devices-and-firmware)

### Find latest installable firmware

```http
GET {{base_url}}/device/get-latest-installable-version?device_id={{device_id}}
```

Returns at most one version from firmware_built, firmware_installing or firmware_installed. An empty data array means no match. The handler requires device_id and does not check a user token.

Read data[0] only when data is nonempty. Compare the version with the installed version before downloading.

**Authentication**

This request sends no Authorization header.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `device_id` | Query | Required | Public device identifier |

**200 OK · Success**

```json
{
  "data": [
    {
      "firmware_version": "1.0.5",
      "status": "firmware_built"
    }
  ]
}
```

[Back to Devices and firmware](#devices-and-firmware)

### Reserve a device

```http
GET {{base_url}}/device/get-device-id?device_model_id={{device_model_id}}
```

**Changes state.** Set confirm_request to `Reserve a device` to send.

This GET may reserve a device, mark firmware installing or start creation. Supply a model key and optionally a hardware identifier to resume a reservation. A 404 with data means a build may be pending. Check before retrying.

Save data.device_id and choose one of data.file_keys for the ESP download. Reuse the hardware identifier on subsequent checks.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `device_model_id` | Query | Required | Model database key |
| `mac_address` | Query | Optional | Optional hardware identifier Disabled in Postman. |

**200 OK · Success**

```json
{
  "data": {
    "device_id": "demo-001",
    "file_keys": [
      "nlink_app",
      "config1"
    ]
  }
}
```

<details>
<summary>404 Not Found · Existing reservation awaiting firmware</summary>

```json
{
  "data": [
    {
      "device_id": "demo-001"
    }
  ]
}
```

</details>

[Back to Devices and firmware](#devices-and-firmware)

### Download firmware as device

```http
GET {{base_url}}/device/download-file?device_id={{device_id}}&file={{file}}
```

Send Device-Token. The app alias selects nlink_app. config2 selects device configuration. A denied file returns 403 and missing compatible firmware or file returns 404. Save the binary response.

Save the response as a file. Confirm installation only after the device has successfully installed the downloaded version.

**Authentication**

Send `Device-Token: {{device_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `device_id` | Query | Required | Public device identifier |
| `file` | Query | Required | Permitted file key without _file_link |
| `current_installed_firmware_version` | Query | Optional | Optional numeric X.Y.Z lower bound Disabled in Postman. |

[Back to Devices and firmware](#devices-and-firmware)

### Download ESP installation file

```http
GET {{base_url}}/device/esp-tool-download-file?device_id={{device_id}}&file={{file}}
```

Use a file key from the reservation. Looks up model firmware first, then device configuration. Returns binary content, 403 for denied access or 404 for an unavailable file.

Use the reserved device ID and request one key per download. Repeat for the other required files before confirming installation.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `device_id` | Query | Required | Public device identifier |
| `file` | Query | Required | Permitted file key without _file_link |

[Back to Devices and firmware](#devices-and-firmware)

### Confirm installation as device

```http
POST {{base_url}}/device/confirm-install
```

**Changes state.** Set confirm_request to `Confirm installation as device` to send.

Send Device-Token and the installed version in JSON. The device and version must exist and the installation token must match. Marks the version installed.

Use the installation credential for this device and report the exact installed version, even if a newer build exists.

**Webhook**

Devices: Firmware Installed (a55e1eae-f074-4d8a-ade2-cf904a751d18)

**Authentication**

Send `Device-Token: {{device_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "device_id": "{{device_id}}",
  "firmware_version": "{{firmware_version}}"
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Confirm installation as ESP operator

```http
POST {{base_url}}/device/esp-tool-confirm-install
```

**Changes state.** Set confirm_request to `Confirm installation as ESP operator` to send.

Use an operator bearer token and omit Device-Token. Confirms the specified device version with caller permissions. Missing identifiers or an unknown version cause rejection.

Use this after flashing through the ESP tool. Keep the operator session active through reservation, download and confirmation.

**Webhook**

Devices: Firmware Installed (a55e1eae-f074-4d8a-ade2-cf904a751d18)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "device_id": "{{device_id}}",
  "firmware_version": "{{firmware_version}}"
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Activate device on asset

```http
POST {{base_url}}/device/connect-to-asset
```

**Changes state.** Set confirm_request to `Activate device on asset` to send.

Use an assigned or inactive device. Supply ntag for an existing asset or asset_name and asset_type together for a new one. For a service truck send asset_type service_truck, asset_name, company, nlink_1 and optionally nlink_2. Invalid links or device status can reject activation.

Check the target tag before sending. Creating an asset requires a name and type together. Read the asset afterward to verify the association.

**Webhook**

Devices: Activate Device By Technician (66924fb6-fd58-4007-9b22-a47c64edf507)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "device_id": "{{device_id}}",
  "ntag": "NT-0042"
}
```

**200 OK · Success**

```json
{}
```

[Back to Devices and firmware](#devices-and-firmware)

### Email manufacturing archive

```http
POST {{base_url}}/device/send-to-manufacture
```

**Changes state.** Set confirm_request to `Email manufacturing archive` to send.

Emails a firmware ZIP and reserves the devices. keys must be a nonempty array of created device database IDs with matching firmware and configuration. Missing files, invalid recipients or mismatched versions fail.

Verify the recipient and device list before sending. A retry can deliver another email.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "keys": [
    1
  ],
  "email": "factory@example.org"
}
```

**200 OK · Success**

```json
{
  "success": true,
  "email": "factory@example.org",
  "filename": "devices.zip",
  "devices": 1
}
```

[Back to Devices and firmware](#devices-and-firmware)

### Download technician file

```http
GET {{base_url}}/device/service-task-file?id={{service_task_id}}
```

Requires read access to the service task and a technician_file. Returns an attachment. Missing input or file fails validation. A failed storage download returns 502.

Use the task record ID from Service tasks. Save the response using its Content-Disposition filename when available.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `id` | Query | Required | Service task primary key |

[Back to Devices and firmware](#devices-and-firmware)

## Events and telemetry

MQTT uses the HTTP gateway. The other three requests have no custom wrapper. Use device-specific payloads and an isolated test receiver.

| Method | Path | Request |
| --- | --- | --- |
| POST | `/flows/trigger/fb8965f9-77e8-4ed7-bc89-eccf234c62a6` | [Create event](#create-event) |
| POST | `/mqtt/device-logs` | [Ingest MQTT device logs](#ingest-mqtt-device-logs) |
| POST | `/flows/trigger/75a3a9cf-80b8-4432-9495-0eba7cf34b29` | [Receive TTN gateway uplink](#receive-ttn-gateway-uplink) |
| POST | `/flows/trigger/b7c498cf-dc09-441d-b3e0-374593629fe7` | [Receive PortaTrace uplink](#receive-portatrace-uplink) |

### Create event

```http
POST {{base_url}}/flows/trigger/fb8965f9-77e8-4ed7-bc89-eccf234c62a6
```

**Changes state.** Set confirm_request to `Create event` to send.

Requires a signed-in user, a readable record and a positive active event type ID. Use assets, restroom_units, restroom_trailers, service_trucks, devices, service_tasks, service_schedules, companies, yards, regions, directus_users or alerts. item_id accepts letters, digits, underscores and hyphens. payload is optional. May create alerts and notifications. The result includes id, status, source_type, company and user_created. Creation failure returns 400 with EVENT_CREATION_FAILED.

Use a real record key in the selected collection. Check for an existing event before retrying a failed request because downstream delivery may already have started.

**Webhook**

Event: Create Webhook (fb8965f9-77e8-4ed7-bc89-eccf234c62a6)

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "collection": "assets",
  "item_id": "{{asset_id}}",
  "event_type": "{{event_type_id}}",
  "payload": {
    "battery": 15
  }
}
```

<details>
<summary>401 Unauthorized · Missing user</summary>

```json
{
  "errors": [
    {
      "message": "Authentication is required to create an event.",
      "extensions": {
        "code": "UNAUTHORIZED"
      }
    }
  ]
}
```

</details>

[Back to Events and telemetry](#events-and-telemetry)

### Ingest MQTT device logs

```http
POST {{base_url}}/mqtt/device-logs
```

**Changes state.** Set confirm_request to `Ingest MQTT device logs` to send.

Send an object or array. topic may also be DeviceID, deviceID or device_id. The gateway strips a trailing -C, -R, -Q or -T and skips entries without an ID. timestamp defaults to receipt time. Stores raw payloads for later processing.

Compare the returned count with the submitted batch size. Entries with no usable topic or device identifier are skipped.

**Webhook**

Gateway: MQTT Gateway Webhook (ae7b5d24-e6c8-401b-d945-2c3f4a5b6d7e)

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
[
  {
    "topic": "{{device_id}}-T",
    "payload": {
      "battery": 85
    },
    "timestamp": "2026-01-01T10:00:00Z"
  }
]
```

**200 OK · Success**

```json
{
  "status": "success",
  "message": "device_logs created",
  "count": 1
}
```

[Back to Events and telemetry](#events-and-telemetry)

### Receive TTN gateway uplink

```http
POST {{base_url}}/flows/trigger/75a3a9cf-80b8-4432-9495-0eba7cf34b29
```

**Changes state.** Set confirm_request to `Receive TTN gateway uplink` to send.

Stores uplink_message as a raw device log using the lowercased dev_eui. received_at defaults to the current time. Use a valid TTN uplink for the target device.

Use this receiver for raw logging. Preserve the original received_at value to retain the uplink time.

**Webhook**

Gateway: TTN Gateway Webhook (75a3a9cf-80b8-4432-9495-0eba7cf34b29)

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "end_device_ids": {
    "dev_eui": "0000000000000001"
  },
  "received_at": "2026-01-01T10:00:00Z",
  "uplink_message": {
    "f_port": 1,
    "frm_payload": "AQID",
    "rx_metadata": []
  }
}
```

**200 OK · Success**

```json
{
  "status": "success",
  "message": "device_log created"
}
```

[Back to Events and telemetry](#events-and-telemetry)

### Receive PortaTrace uplink

```http
POST {{base_url}}/flows/trigger/b7c498cf-dc09-441d-b3e0-374593629fe7
```

**Changes state.** Set confirm_request to `Receive PortaTrace uplink` to send.

Use a registered DevEUI, received_at, radio metadata, port and base64 frame compatible with the model decoder. Writes PortaTrace data. Missing or incompatible decoders can fail processing. The response includes the entire execution chain and should be kept private.

Use this receiver for model-specific decoding. Replace the sample base64 frame and port with values from the same uplink.

**Webhook**

PortaTrace: Get Data from TTN (b7c498cf-dc09-441d-b3e0-374593629fe7)

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "end_device_ids": {
    "dev_eui": "0000000000000001"
  },
  "received_at": "2026-01-01T10:00:00Z",
  "uplink_message": {
    "f_port": 1,
    "frm_payload": "AQID",
    "rx_metadata": []
  }
}
```

[Back to Events and telemetry](#events-and-telemetry)

## Company and application modules

Signed-in application users. Access checks reflect the current role. Module routes are separate from the company read API.

| Method | Path | Request |
| --- | --- | --- |
| GET | `/company-profile-endpoint/access` | [Check profile access](#check-profile-access) |
| GET | `/company-profile-endpoint/me` | [Read linked company](#read-linked-company) |
| PATCH | `/company-profile-endpoint/me` | [Update linked company](#update-linked-company) |
| POST | `/company-timezone/resolve` | [Resolve company timezone](#resolve-company-timezone) |
| GET | `/neurofy-notifications/types` | [Look up inbox notification types](#look-up-inbox-notification-types) |
| GET | `/neurofy-collection-download/access` | [Check collection download access](#check-collection-download-access) |
| GET | `/neurofy-collection-download/items/{{collection}}` | [Download visible rows](#download-visible-rows) |
| GET | `/neurofy-sidebar-endpoint/menu` | [Load sidebar menu](#load-sidebar-menu) |
| GET | `/neurofy-sidebar-endpoint/session` | [Read sidebar preferences](#read-sidebar-preferences) |
| GET | `/nextjs-iframe-endpoint/access` | [Check embedded dashboard access](#check-embedded-dashboard-access) |
| GET | `/nextjs-iframe-endpoint/token` | [Get embedded dashboard token](#get-embedded-dashboard-token) |
| GET | `/release-notes-endpoint/feed` | [Read release notes](#read-release-notes) |

### Check profile access

```http
GET {{base_url}}/company-profile-endpoint/access
```

Checks Company Admin access.

Show the profile editor only when data.allowed is true. The profile read can still return null if no company is linked.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": {
    "allowed": true
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Read linked company

```http
GET {{base_url}}/company-profile-endpoint/me
```

Company Admin only. Returns the linked company under data or null if unlinked. Other roles receive 403.

Load the current values before editing. Treat data equal to null as an unlinked account.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": null
}
```

[Back to Company and application modules](#company-and-application-modules)

### Update linked company

```http
PATCH {{base_url}}/company-profile-endpoint/me
```

**Changes state.** Set confirm_request to `Update linked company` to send.

Company Admin only. Send editable fields for your company. Identity, status, billing, audit, sort and $-prefixed keys are ignored. Returns the updated record under data, 400 for no editable fields or 404 for no linked company.

Send only changed fields. Use the returned company to refresh the editor after a successful update.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "name": "Example Services"
}
```

[Back to Company and application modules](#company-and-application-modules)

### Resolve company timezone

```http
POST {{base_url}}/company-timezone/resolve
```

Use me for the signed-in user. For one visible record send {"mode":"record","collection":"assets","path":"company.timezone","id":42} to get a timezone or null. For rows send {"mode":"rows","collection":"assets","path":"company.timezone","field":"date_created","values":["2026-01-01T10:00:00Z"]}. Up to 100 timestamps match within 1 ms. Returns [timestamp, timezone] pairs under data. Invalid modes return 400.

Use me for the caller’s default, record for a detail page and rows for a list. Match rows by timestamp and provide a fallback for null.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "mode": "me"
}
```

**200 OK · Success**

```json
{
  "data": {
    "hasCompany": true,
    "timezone": "Europe/Vienna"
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Look up inbox notification types

```http
GET {{base_url}}/neurofy-notifications/types?ids=1,2
```

Maps the current recipient’s notification IDs to types. Missing links are omitted.

Use inbox notification IDs. If a key is absent, keep the default presentation for that notification.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `ids` | Query | Optional | Comma-separated positive IDs, up to 50 distinct values |

**200 OK · Success**

```json
{
  "data": {
    "1": "critical",
    "2": "info"
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Check collection download access

```http
GET {{base_url}}/neurofy-collection-download/access?collection={{collection}}
```

Checks download permission for the collection key.

Check data.canDownload for the exact collection you intend to export.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `collection` | Query | Required | Collection key |

**200 OK · Success**

```json
{
  "data": {
    "canDownload": true
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Download visible rows

```http
GET {{base_url}}/neurofy-collection-download/items/{{collection}}?fields=id
```

Reads every matching row as JSON with the caller’s permissions. Does not paginate. Both download and read permission are required.

Select fields and filter rows before downloading large collections. The response is a JSON array under data.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `collection` | Path | Required | Collection key |
| `fields` | Query | Optional | Comma-separated fields |
| `sort` | Query | Optional | Sort fields Disabled in Postman. |
| `search` | Query | Optional | Text search Disabled in Postman. |
| `filter[id][_eq]` | Query | Optional | Item filter Disabled in Postman. |

**200 OK · Success**

```json
{
  "data": [
    {
      "id": 42
    }
  ]
}
```

[Back to Company and application modules](#company-and-application-modules)

### Load sidebar menu

```http
GET {{base_url}}/neurofy-sidebar-endpoint/menu
```

Returns visible navigation entries under data. Unresolved links are pruned.

Build navigation from the returned entries and respect each link’s target when opening it.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

[Back to Company and application modules](#company-and-application-modules)

### Read sidebar preferences

```http
GET {{base_url}}/neurofy-sidebar-endpoint/session
```

Returns overlay preference and default home path.

Use useOverlaySidebar to choose the layout and defaultHomePath for the initial destination.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": {
    "useOverlaySidebar": true,
    "defaultHomePath": "/content/assets"
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Check embedded dashboard access

```http
GET {{base_url}}/nextjs-iframe-endpoint/access
```

Returns admin, company or null.

Use the returned access level to select the dashboard. A null value means no dashboard is available.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": {
    "access": "company"
  }
}
```

[Back to Company and application modules](#company-and-application-modules)

### Get embedded dashboard token

```http
GET {{base_url}}/nextjs-iframe-endpoint/token
```

Returns token, directusUrl and iframeAppUrl. Keep the token private. Returns 401 for an unresolved session or 500 for missing app URL configuration.

Pass the short-lived token only to the intended embedded application. Request a fresh token when it expires.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

[Back to Company and application modules](#company-and-application-modules)

### Read release notes

```http
GET {{base_url}}/release-notes-endpoint/feed
```

Returns the internal or customer feed according to caller privileges.

Use showProductTabs to decide whether to render product filters. The server already selects notes for the audience.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "audience": "customer",
  "showProductTabs": false,
  "products": [],
  "notes": []
}
```

[Back to Company and application modules](#company-and-application-modules)

## Administration

Use a trusted administrative environment. Inspect existing options and back up the target before making changes. Remote credentials belong in a private local environment.

| Method | Path | Request |
| --- | --- | --- |
| GET | `/flows-sort-endpoint/access` | [Check flow sorting access](#check-flow-sorting-access) |
| GET | `/flows-sort-endpoint/manual` | [List manual flows](#list-manual-flows) |
| PATCH | `/flows-sort-endpoint/order` | [Save manual flow order](#save-manual-flow-order) |
| GET | `/flow-manager-endpoint/flow-manager/dashboard/{{flow_id}}` | [Read flow activity](#read-flow-activity) |
| POST | `/flow-manager-endpoint/flow-manager/sync-counters` | [Recalculate flow counters](#recalculate-flow-counters) |
| POST | `/flow-manager-endpoint/flow-manager/process` | [Send a flow manager request](#send-a-flow-manager-request) |
| POST | `/flow-manager-endpoint/flow-manager/push-to-cloud` | [Push flow to remote instance](#push-flow-to-remote-instance) |
| POST | `/safe-rename/collections/rename` | [Rename collection](#rename-collection) |
| POST | `/safe-rename/fields/rename` | [Rename fields](#rename-fields) |

### Check flow sorting access

```http
GET {{base_url}}/flows-sort-endpoint/access
```

Checks module access for the signed-in user.

Call this before showing the sorting controls. Continue to List manual flows only when data.allowed is true.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": {
    "allowed": true
  }
}
```

[Back to Administration](#administration)

### List manual flows

```http
GET {{base_url}}/flows-sort-endpoint/manual
```

Requires sorting access. Returns id, name, status, sort, date_created, trigger and options for each manual flow.

Keep the original options object for every flow you reorder so unrelated settings survive the update.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**200 OK · Success**

```json
{
  "data": []
}
```

[Back to Administration](#administration)

### Save manual flow order

```http
PATCH {{base_url}}/flows-sort-endpoint/order
```

**Changes state.** Set confirm_request to `Save manual flow order` to send.

Requires sorting access. Each entry replaces the entire options object. Copy existing options from List manual flows and change only collection_sort. Accepts a nonempty array or an items wrapper. Returns 400 for an empty list and 403 if denied.

Preserve the other collection_sort entries. Reload the list after saving to verify the new order.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "items": [
    {
      "id": "{{flow_id}}",
      "options": {
        "collection_sort": {
          "assets": 1
        }
      }
    }
  ]
}
```

**200 OK · Success**

```json
{
  "data": {
    "ok": true,
    "count": 1
  }
}
```

[Back to Administration](#administration)

### Read flow activity

```http
GET {{base_url}}/flow-manager-endpoint/flow-manager/dashboard/{{flow_id}}?page={{page}}&limit={{limit}}
```

Supply a flow UUID. Returns counters and a page of activity. Missing flows return 404.

Use the counters for the overall result and activityHistories for the selected page. The default page size is 10.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

| Parameter | Location | Use | Description |
| --- | --- | --- | --- |
| `flow_id` | Path | Required | Flow UUID |
| `page` | Query | Optional | Defaults to 1 |
| `limit` | Query | Optional | Defaults to 10 |

**200 OK · Success**

```json
{
  "successCount": 1,
  "errorCount": 0,
  "activityHistories": []
}
```

[Back to Administration](#administration)

### Recalculate flow counters

```http
POST {{base_url}}/flow-manager-endpoint/flow-manager/sync-counters
```

**Changes state.** Set confirm_request to `Recalculate flow counters` to send.

Scans activity for every flow and writes success and error counters. Returns a flows array or a 500 error.

Run after activity data changes. Reload the activity dashboard for a particular flow to see its current totals.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

Send this request without a body.

**200 OK · Success**

```json
{
  "flows": []
}
```

[Back to Administration](#administration)

### Send a flow manager request

```http
POST {{base_url}}/flow-manager-endpoint/flow-manager/process
```

**Changes state.** Set confirm_request to `Send a flow manager request` to send.

Forwards method and payload to the configured URL and returns the remote body. Optional staticToken authorizes the destination. Use only a trusted destination. A remote failure returns 500 with error and status.

The destination sees a server-side request. The optional destination token is separate from the caller’s bearer token.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "url": "https://example.org/status",
  "method": "GET"
}
```

[Back to Administration](#administration)

### Push flow to remote instance

```http
POST {{base_url}}/flow-manager-endpoint/flow-manager/push-to-cloud
```

**Changes state.** Set confirm_request to `Push flow to remote instance` to send.

Supply a local flow UUID and a trusted remote server URL with its own token. Creates an inactive flow or updates the remote definition and operations. An empty response object can also occur on failure. Verify the destination.

Verify the target URL and flow UUID before sending. Check the remote operations and activation state afterward.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "flowId": "{{flow_id}}",
  "config": {
    "url": "{{remote_url}}",
    "staticToken": "{{remote_token}}"
  }
}
```

**200 OK · Success**

```json
{}
```

[Back to Administration](#administration)

### Rename collection

```http
POST {{base_url}}/safe-rename/collections/rename
```

**Changes state.** Set confirm_request to `Rename collection` to send.

Administrator only. Changes the database schema. Use distinct database-safe names for a non-system collection. Returns 400 on validation failure or 403 without admin privileges.

Review dependent queries and clients first. After success, use the new key in collection downloads and other saved requests.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "sourceCollection": "example_old",
  "targetCollection": "example_new"
}
```

**200 OK · Success**

```json
{
  "message": "Collection renamed successfully"
}
```

[Back to Administration](#administration)

### Rename fields

```http
POST {{base_url}}/safe-rename/fields/rename
```

**Changes state.** Set confirm_request to `Rename fields` to send.

Administrator only. Changes the database schema. Provide a non-system collection and a nonempty list of source and target names. Returns 400 for invalid names or 403 without admin privileges.

Check all source and target names in the batch. Update saved field selections and filters after renaming.

**Authentication**

Send `Authorization: Bearer {{access_token}}`.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "collection": "example_collection",
  "fields": [
    {
      "sourceField": "old_label",
      "targetField": "new_label"
    }
  ]
}
```

**200 OK · Success**

```json
{
  "message": "Field(s) renamed successfully"
}
```

[Back to Administration](#administration)

## Routing service

Separate FastAPI service on ROUTING_SERVICE_PORT. No bearer token is forwarded.

| Method | Path | Request |
| --- | --- | --- |
| GET | `/` | [Check routing health](#check-routing-health) |
| POST | `/route` | [Plan truck routes](#plan-truck-routes) |

### Check routing health

```http
GET {{routing_url}}/
```

Checks whether the service is responding.

Expect status equal to ok. This checks service availability without calculating any routes.

**Authentication**

This request sends no Authorization header.

**200 OK · Success**

```json
{
  "status": "ok"
}
```

[Back to Routing service](#routing-service)

### Plan truck routes

```http
POST {{routing_url}}/route
```

Computes ordered stops and a google_maps_url per truck without saving. Provide trucks with ISO shift times, assets with service duration in seconds and a traffic array with hours 0–23 and positive multipliers. Speed defaults to 40 km/h and maximum work to 28800 seconds. Invalid input returns 422.

Read stops in order for each truck. Distances are in metres and travel times in seconds. Compare returned task IDs with the submitted tasks to find unassigned work.

**Authentication**

This request sends no Authorization header.

**Request body**

Send JSON with `Content-Type: application/json`.

```json
{
  "avg_speed_kmh": 40,
  "max_work_seconds": 28800,
  "trucks": [
    {
      "truck_id": 1,
      "location": {
        "lat": 48.2,
        "lon": 16.37
      },
      "start_time": "2026-01-01T08:00:00Z",
      "end_time": "2026-01-01T16:00:00Z"
    }
  ],
  "assets": [
    {
      "task_id": 3,
      "asset_id": 42,
      "location": {
        "lat": 48.21,
        "lon": 16.38
      },
      "service_duration_s": 600
    }
  ],
  "traffic": [
    {
      "hour": 8,
      "multiplier": 1.2
    }
  ]
}
```

[Back to Routing service](#routing-service)
