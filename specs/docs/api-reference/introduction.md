---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.archil.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.archil.com/llms.txt
> Use this file to discover all available pages before exploring further.

# API Reference

> Programmatic access to the Archil Control Plane

The Archil Control Plane API provides programmatic access to manage disks, mounts, and API keys in the Archil distributed filesystem platform.

> [!NOTE]
>
> **API keys vs. disk tokens.** API keys authenticate requests to this Control Plane API and are scoped to your account. [Disk tokens](https://docs.archil.com/concepts/authorization.md#token-based-disk-authorization) are a separate kind of credential, scoped to a single disk, used by clients when mounting. The two are not interchangeable.

## Base URL

Each region has its own control plane endpoint:

| Region | Region ID | Endpoint |
| - | - | - |
| AWS US East (N. Virginia) | `aws-us-east-1` | `control.green.us-east-1.aws.prod.archil.com` |
| AWS EU West (Ireland) | `aws-eu-west-1` | `control.green.eu-west-1.aws.prod.archil.com` |
| AWS US West (Oregon) | `aws-us-west-2` | `control.green.us-west-2.aws.prod.archil.com` |
| GCP US Central (Iowa) | `gcp-us-central1` | `control.blue.us-central1.gcp.prod.archil.com` |

## Authentication

All endpoints require an API key, sent as a bearer token:

```
Authorization: Bearer key-...
```

Use the full key, including its `key-` prefix. The older form without the `Bearer` scheme (`Authorization: key-...`) is still accepted.
API keys are specific to the region they were created in, so send requests to that region's control plane host.

Create API keys in the [Archil Console](https://console.archil.com) or via the API.

## Response format

All responses use a consistent envelope:

```json Success Response theme={null}
{
  "success": true,
  "data": { ... }
}
```

```json Error Response theme={null}
{
  "success": false,
  "error": "Error message"
}
```

## HTTP status codes

| Code | Description |
| - | - |
| `200` | Success |
| `202` | Accepted; an asynchronous operation started |
| `400` | Bad request (validation error) |
| `401` | Missing or invalid credentials |
| `403` | Forbidden (the key lacks permission, or the plan doesn't allow the request) |
| `404` | Not found |
| `409` | Resource state conflict |
| `429` | Capacity or concurrency limit reached |
| `500` | Internal server error |
| `503` | Feature unavailable or lifecycle transition temporarily blocked |

## Disk ID format

Disks are identified by a unique ID in the format:

```
dsk-{16 hex characters}
```

For example: `dsk-0123456789abcdef`

## Getting started

> [!NOTE]
>
> Signing up for Archil is free with no credit card required. [Create your free account](https://console.archil.com) to get an API key and start building.

1. [Create an API key](https://docs.archil.com/api-reference/tokens/create-token.md) in the console or via API
2. Use the key in the `Authorization` header for all requests
3. [Create your first disk](https://docs.archil.com/api-reference/disks/create-disk.md) or [persistent sandbox](https://docs.archil.com/api-reference/sandboxes/create-sandbox.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
