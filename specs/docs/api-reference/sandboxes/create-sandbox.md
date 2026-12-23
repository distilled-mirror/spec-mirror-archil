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

# Create Sandbox

> Provisions a sandbox VM with the requested shape and an internal,
persistent Archil disk backing its root filesystem. This backing disk
cannot be disabled or replaced with an existing disk. Use `mounts`
to attach additional existing disks at guest paths; omit it or pass
an empty list to create a sandbox without additional disks.
By default the response reports `pending` after
the runtime accepts the start. Set `wait=true` to hold for `running`; if
the wait budget expires, the response remains `pending` and startup
continues.




## OpenAPI

````yaml POST /api/sandboxes
openapi: 3.1.0
info:
  title: Archil Control Plane API
  description: >
    The Archil Control Plane API provides programmatic access to manage disks,

    persistent sandboxes, mounts, and API keys in the Archil distributed

    filesystem platform.


    API keys authenticate requests to this control plane and are scoped to

    your account. They are distinct from *disk tokens*, which are per-disk

    credentials used by clients when mounting a disk.


    ## Authentication


    All endpoints require an API key, sent as a bearer token:


    ```

    Authorization: Bearer key-...

    ```


    Use the full key, including its `key-` prefix. The older form without the
    `Bearer` scheme is still accepted.


    Create API keys in the [Archil Console](https://console.archil.com) or via
    the API.


    ## Response Format


    All responses use a consistent envelope:


    ```json

    {
      "success": true,
      "data": { ... }
    }

    ```


    Or on error:


    ```json

    {
      "success": false,
      "error": "Error message"
    }

    ```
  version: 1.0.0
  contact:
    email: support@archil.com
    url: https://archil.com
servers:
  - url: https://control.green.us-east-1.aws.prod.archil.com
    description: AWS US East (N. Virginia) — aws-us-east-1
  - url: https://control.green.eu-west-1.aws.prod.archil.com
    description: AWS EU West (Ireland) — aws-eu-west-1
  - url: https://control.green.us-west-2.aws.prod.archil.com
    description: AWS US West (Oregon) — aws-us-west-2
  - url: https://control.blue.us-central1.gcp.prod.archil.com
    description: GCP US Central (Iowa) — gcp-us-central1
security:
  - ApiKeyAuth: []
tags:
  - name: Disks
    description: Create, read, update, and delete disks
  - name: Serverless Execution
    description: Run commands on a disk without provisioning compute
  - name: Sandboxes
    description: Manage persistent sandbox virtual machines
  - name: Disk Users
    description: Manage authorized users on disks
  - name: API Tokens
    description: >-
      Manage API keys (also called API tokens) used to authenticate Control
      Plane API requests. Distinct from disk tokens.
paths:
  /api/sandboxes:
    post:
      tags:
        - Sandboxes
      summary: Create a sandbox
      description: |
        Provisions a sandbox VM with the requested shape and an internal,
        persistent Archil disk backing its root filesystem. This backing disk
        cannot be disabled or replaced with an existing disk. Use `mounts`
        to attach additional existing disks at guest paths; omit it or pass
        an empty list to create a sandbox without additional disks.
        By default the response reports `pending` after
        the runtime accepts the start. Set `wait=true` to hold for `running`; if
        the wait budget expires, the response remains `pending` and startup
        continues.
      operationId: createSandbox
      parameters:
        - $ref: '#/components/parameters/Wait'
      requestBody:
        required: false
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateSandboxRequest'
            example:
              name: agent-workspace
              base_image: python:3.13
              vcpu_count: 2
              mem_size_mib: 4096
              mounts:
                - disk_id: dsk-0123456789abcdef
                  path: /mnt/archil
      responses:
        '202':
          description: The sandbox was created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiResponse_Sandbox'
              example:
                success: true
                data:
                  sandbox_id: 019d158e-7100-7000-8000-0123456789ab
                  name: agent-workspace
                  status: pending
                  vcpu_count: 2
                  mem_size_mib: 4096
                  max_ttl_seconds: 129600
                  idle_ttl_seconds: 1800
                  max_concurrent_execs: 32
                  enable_service_ingress: false
                  base_image: python:3.13
                  mounts:
                    - disk_id: dsk-0123456789abcdef
                      path: /mnt/archil
                  created_at: '2026-10-06T12:00:00Z'
                  last_active_at: '2026-10-06T12:00:00Z'
        '400':
          description: Invalid request body or parameters
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              examples:
                invalidBody:
                  summary: Malformed JSON body
                  value:
                    success: false
                    error: Invalid request body
                    code: bad_request
                conflictingImages:
                  summary: Both image selectors supplied
                  value:
                    success: false
                    error: base_image and image_id are mutually exclusive
                    code: bad_request
        '401':
          $ref: '#/components/responses/PlainTextUnauthorized'
        '404':
          description: Image or mount disk not found or not accessible to this account
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              examples:
                imageNotFound:
                  summary: Image not found
                  value:
                    success: false
                    error: Sandbox image not found
                    code: not_found
                diskNotFound:
                  summary: Mount disk not found or not owned by this account
                  value:
                    success: false
                    error: 'mounts[0]: disk dsk-0123456789abcdef not found'
                    code: not_found
        '409':
          description: >-
            Sandbox name already exists, or the selected image has no successful
            build
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              examples:
                nameConflict:
                  summary: Name already in use
                  value:
                    success: false
                    error: A sandbox with this name already exists
                    code: sandbox_name_conflict
                imageNotReady:
                  summary: No successful image build
                  value:
                    success: false
                    error: >-
                      Sandbox image has no finished build; poll it until it is
                      ready
                    code: image_not_ready
        '500':
          $ref: '#/components/responses/SandboxInternalError'
        '503':
          $ref: '#/components/responses/SandboxUnavailable'
        '504':
          $ref: '#/components/responses/SandboxTimeout'
components:
  parameters:
    Wait:
      name: wait
      in: query
      required: false
      description: Hold the request for a completed sandbox lifecycle transition
      schema:
        type: boolean
        default: false
  schemas:
    CreateSandboxRequest:
      type: object
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 63
          pattern: ^[a-z0-9]([-a-z0-9]*[a-z0-9])?$
          description: >-
            Sandbox name, unique within the account. A random word-list name is
            generated when omitted.
        vcpu_count:
          type: integer
          minimum: 1
          maximum: 32
          default: 1
        mem_size_mib:
          type: integer
          minimum: 256
          maximum: 65536
          default: 2048
        base_image:
          type: string
          description: >-
            Public Linux OCI image reference with a linux/amd64 manifest for
            Archil's public sandbox service. Docker shorthand and tags are
            accepted; the deployment's platform manifest is pinned at creation.
            Defaults to `ghcr.io/archil-data/sandbox` (Debian with Node.js,
            Python, Go, Rust, Java, Docker, git, a C toolchain, and the Claude
            Code, Codex, and opencode CLIs) when neither this nor `image_id` is
            set. Mutually exclusive with `image_id`.
        image_id:
          type: string
          pattern: ^[0-9a-f]{64}$
          description: >-
            ID from [Build Image](/api-reference/images/build-image), for a
            public or private image. For private images, build with
            `registry_auth` first, then pass the returned ID here. The sandbox
            boots the image's current `digest`. Mutually exclusive with
            `base_image`.
        ports:
          type: array
          description: TCP ports to expose publicly when the sandbox is created.
          items:
            type: integer
            minimum: 1
            maximum: 65535
        enable_service_ingress:
          type: boolean
          default: false
          description: >-
            Allow services inside the sandbox to expose ingress. When false,
            services still run but their ports must be exposed explicitly
            through the API. Retained across starts, resumes, and forks.
        env:
          type: object
          additionalProperties:
            type: string
          description: Environment variables applied to every process
        labels:
          type: object
          maxProperties: 32
          additionalProperties:
            type: string
            pattern: ^[A-Za-z0-9._-]{1,63}$
          description: >-
            Key-value labels for finding the sandbox later. Keys and values are
            1-63 letters, numbers, `.`, `_`, or `-`. Keys that start with
            `archil.` are reserved.
        network:
          $ref: '#/components/schemas/SandboxNetwork'
        mounts:
          type: array
          description: >-
            Archil disks mounted inside the guest for the first session; `start`
            can replace them for later sessions. Inherited by forks. A sandbox
            with mounts must be stopped before it can be forked.
          items:
            $ref: '#/components/schemas/SandboxMount'
        max_ttl_seconds:
          type: integer
          minimum: 60
          maximum: 129600
          default: 129600
          description: >-
            Lifetime budget applied independently to each powered-on session.
            When it runs out, `on_timeout` applies. Timeout resets cannot extend
            a session beyond 36 hours.
        idle_ttl_seconds:
          type: integer
          minimum: 0
          maximum: 129600
          default: 1800
          description: >-
            Seconds without a direct process connection before `on_timeout`
            applies. Defaults to 1800 (30 minutes) when omitted. Zero disables
            idle expiry.
        on_timeout:
          type: string
          enum:
            - pause
            - delete
          default: pause
          description: >-
            What happens when `max_ttl_seconds` or `idle_ttl_seconds` runs out.
            `pause` preserves memory and processes for resume. `delete` deletes
            the sandbox with its root filesystem; a sandbox that has forks is
            stopped instead. Inherited by forks.
        max_concurrent_execs:
          type: integer
          minimum: 1
          maximum: 256
          default: 32
          description: >-
            Maximum number of concurrently attached process sessions. Detached
            processes and one-shot process controls do not count.
    ApiResponse_Sandbox:
      type: object
      required:
        - success
        - data
      properties:
        success:
          type: boolean
          example: true
        data:
          $ref: '#/components/schemas/Sandbox'
    ErrorResponse:
      type: object
      required:
        - success
        - error
      properties:
        success:
          type: boolean
          example: false
        error:
          type: string
          example: Invalid request parameters
        code:
          type: string
          description: Stable machine-readable error code.
    SandboxNetwork:
      type: object
      description: >
        Sandbox network policy. New sandboxes on the Free plan use a

        [managed allowlist](/compute/sandboxes/firewall#free-plan-allowlist).

        Start/resume and forks retain the stored policy. For paid accounts,
        egress is unrestricted when omitted.
      properties:
        egress:
          $ref: '#/components/schemas/SandboxEgressPolicy'
    SandboxMount:
      type: object
      required:
        - disk_id
      properties:
        disk_id:
          type: string
          pattern: ^dsk-[0-9a-f]{16}$
          description: >-
            Existing disk owned by your account in the sandbox's region. A
            sandbox's internal root disk cannot be used here.
        path:
          type: string
          description: >-
            Absolute guest directory to mount at. Required when more than one
            disk is mounted; a sole mount defaults to /mnt/archil. Paths cannot
            overlap or contain whitespace, control characters, empty components,
            . or .. components, or a trailing slash. The root directory and
            guest system directories (/usr, /etc, /var, /opt, /dev, ...) and
            their descendants are reserved. A disk can be mounted once per
            sandbox.
        subdirectory:
          type: string
          description: Relative subdirectory of the disk to expose instead of its root.
        read_only:
          type: boolean
          default: false
        conditional:
          type: boolean
          default: false
          description: >-
            Mount in conditional mode, which lets this mount write to the disk
            without a delegation checkout, allowing concurrent writers.
        queue_ms:
          type: integer
          minimum: 1
          description: >-
            Milliseconds to wait for the disk's exclusive root delegation before
            the mount fails. Not allowed with read_only or conditional.
    Sandbox:
      type: object
      required:
        - sandbox_id
        - name
        - status
        - vcpu_count
        - mem_size_mib
        - max_ttl_seconds
        - idle_ttl_seconds
        - max_concurrent_execs
        - base_image
        - created_at
        - last_active_at
      properties:
        sandbox_id:
          type: string
          format: uuid
        name:
          type: string
          minLength: 1
          maxLength: 63
          pattern: ^[a-z0-9]([-a-z0-9]*[a-z0-9])?$
          description: Sandbox name.
        status:
          $ref: '#/components/schemas/SandboxState'
        vcpu_count:
          type: integer
        mem_size_mib:
          type: integer
        max_ttl_seconds:
          type: integer
          description: >-
            Lifetime budget applied independently to each powered-on session.
            Expiry pauses the sandbox, preserving memory and processes for
            resume. Defaults to 36 hours. Timeout resets cannot extend a session
            beyond 36 hours.
        idle_ttl_seconds:
          type: integer
          description: >-
            Seconds without a direct process connection before the sandbox
            pauses, preserving memory and processes for resume. Zero disables
            idle expiry.
        max_concurrent_execs:
          type: integer
          description: >-
            Maximum number of concurrently attached process sessions. Detached
            processes and one-shot process controls do not count.
        base_image:
          type: string
          description: >-
            OCI reference requested when the sandbox was created. Empty for a
            sandbox created from `image_id`.
        image_digest:
          type: string
          description: Image digest the sandbox was created from, if any.
        platform:
          type: string
          enum:
            - amd64
          description: >-
            Sandbox CPU architecture. Archil's public sandbox service runs on
            amd64. This response field is not a creation option; callers cannot
            select an architecture per sandbox.
        labels:
          type: object
          additionalProperties:
            type: string
          description: Labels set when the sandbox was created or forked.
        on_timeout:
          type: string
          enum:
            - pause
            - delete
          description: What happens when either timeout runs out.
        endpoints:
          type: array
          description: Public hostnames published by enabled sandbox services.
          items:
            $ref: '#/components/schemas/SandboxEndpoint'
        enable_service_ingress:
          type: boolean
          default: false
          description: >-
            Whether services inside the sandbox can expose ingress. Explicit API
            port exposure remains available regardless of this setting.
        mounts:
          type: array
          items:
            $ref: '#/components/schemas/SandboxMount'
        created_at:
          type: string
          format: date-time
        running_at:
          type: string
          format: date-time
        finished_at:
          type: string
          format: date-time
        last_active_at:
          type: string
          format: date-time
        exit_reason:
          type: string
        checkpoint:
          type: string
          description: |
            Disk checkpoint the current session leaves behind. Present while
            pausing, paused, stopping, or stopped, and committed once the
            sandbox is paused or stopped. Pass it to the fork endpoint to fork
            exactly this state.
    SandboxEgressPolicy:
      type: object
      description: >-
        Denied addresses block all traffic to them, and allowed addresses admit
        all traffic to them regardless of domain rules. Other connections are
        matched by TLS SNI, or HTTP Host on any port, against domain denies,
        then domain allows, then the default. When domain rules are present, TCP
        connections without a hostname are denied; UDP follows the address rules
        and the default, except that UDP port 443 is denied. Header transforms,
        forwarding, and drain selectors apply to plaintext HTTP on any port, and
        to TLS on any port whose handshake offers HTTP through ALPN (or, on port
        443, offers no ALPN).
      required:
        - default
      properties:
        default:
          $ref: '#/components/schemas/SandboxNetworkAction'
        allow:
          type: array
          items:
            oneOf:
              - type: string
              - $ref: '#/components/schemas/SandboxEgressRule'
          description: >-
            Allowed IPv4 addresses, CIDR ranges, lowercase domain patterns using
            `*` wildcards, or target objects with optional outbound request
            transformations. The first matching domain rule wins, including its
            transformations and forwarding. `*` matches zero or more characters,
            including dots. A leading `*.` matches subdomains but not the apex
            domain, including when applying transformations. For IP ranges, use
            a CIDR range; wildcards such as `10.0.0.*` are rejected.
        deny:
          type: array
          items:
            type: string
          description: >-
            Denied IPv4 addresses, CIDR ranges, or lowercase domain patterns
            using `*` wildcards. `*` matches zero or more characters, including
            dots. A leading `*.` matches subdomains but not the apex domain. For
            IP ranges, use a CIDR range; wildcards such as `10.0.0.*` are
            rejected.
        drain_on_pause:
          type: array
          description: >-
            Optional hosts whose HTTP(S) requests should finish before pausing,
            regardless of URL path. Pausing gates new matching requests and
            waits up to ten minutes by default for active responses, including
            streams, before taking a snapshot. Errors stop counting, and expiry
            proceeds with the snapshot. This does not limit requests during
            normal operation. Selectors do not grant network access. Matching
            uses the original request host before transformations or forwarding.
            Policies with domain rules apply selectors on any port; policies
            with only selectors apply them on TCP ports 80 and 443. Connections
            may need to be retried after resume.
          items:
            type: string
            description: >-
              Lowercase hostname pattern without a scheme, port, or path.
              Asterisk matches zero or more characters; *.example.com matches
              subdomains, not example.com. Use * for every host.
            example: bedrock-runtime.*.amazonaws.com
    SandboxState:
      type: string
      enum:
        - pending
        - running
        - pausing
        - paused
        - stopping
        - stopped
        - exited
        - failed
        - deleting
        - deleted
    SandboxEndpoint:
      type: object
      required:
        - port
        - hostname
      properties:
        port:
          type: integer
          minimum: 1
          maximum: 65535
        hostname:
          type: string
    SandboxNetworkAction:
      type: string
      enum:
        - allow
        - deny
    SandboxEgressRule:
      type: object
      additionalProperties: false
      required:
        - target
      properties:
        target:
          type: string
          description: >-
            Target allowed by this rule. Effective transformations and
            forwarding require an exact or wildcard lowercase domain.
        transform:
          $ref: '#/components/schemas/SandboxEgressTransform'
        forward_url:
          type: string
          format: uri
          description: >-
            Absolute public HTTPS URL that receives this rule's permitted HTTP
            and HTTPS requests instead of their original upstream. Requires a
            lowercase domain; IP addresses, credentials, queries, and fragments
            are rejected. Protected and private destination addresses are
            blocked. The original path and query are appended to this URL's path
            prefix. Archil overwrites the archil-forwarded-host,
            archil-forwarded-scheme, archil-forwarded-port,
            archil-forwarded-path, and archil-sandbox-id headers with request
            metadata. A transform on the same rule is applied before forwarding.
    SandboxEgressTransform:
      type: object
      description: >-
        Optional outbound HTTPS request transformations. An omitted or empty
        transform leaves the rule as an ordinary allow without request
        mutations.
      additionalProperties: false
      properties:
        headers:
          type: object
          additionalProperties:
            type: string
          description: >-
            Outbound HTTPS request headers to set, overwriting values supplied
            by the sandbox. Values are write-only; responses return each header
            name with the value `[REDACTED]`. To change a value, replace the
            policy with the new value.
  responses:
    PlainTextUnauthorized:
      description: Missing or invalid authentication credentials
      content:
        text/plain:
          schema:
            type: string
          examples:
            missingAuthorization:
              summary: Missing Authorization header
              value: Must provide an Authorization header
            invalidCredentials:
              summary: Invalid credentials
              value: Unauthorized
    SandboxInternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            success: false
            error: Internal error processing sandbox request
            code: internal_server_error
    SandboxUnavailable:
      description: >-
        Sandbox capacity or runtime temporarily unavailable, or sandboxes are
        disabled
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          examples:
            noCapacity:
              summary: No capacity
              value:
                success: false
                error: No sandbox capacity is available; retry
                code: no_capacity
            runtimeRetryable:
              summary: Retryable runtime failure
              value:
                success: false
                error: Sandbox lifecycle request is temporarily blocked; retry
                code: runtime_retryable
            notEnabled:
              summary: Sandboxes disabled
              value:
                success: false
                error: Sandboxes are not enabled on this controlplane
                code: not_enabled
    SandboxTimeout:
      description: Request timed out; retry
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            success: false
            error: Sandbox request timed out; retry
            code: timeout
  securitySchemes:
    ApiKeyAuth:
      type: http
      scheme: bearer
      description: Archil API key, including its `key-` prefix

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
