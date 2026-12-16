---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.fabro.sh/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.fabro.sh/llms.txt
> Use this file to discover all available pages before exploring further.

# Create environment

> Creates a server-owned environment definition in the environment catalog.
REST environment requests only accept inline Dockerfile content; local
Dockerfile paths are supported by workflow/settings files but rejected
by this API.




## OpenAPI

````yaml /api-reference/fabro-api.yaml post /api/v1/environments
openapi: 3.1.0
info:
  title: Fabro Run API
  version: 0.2.0
  description: HTTP API for managing Fabro workflow run executions.
servers: []
security:
  - BearerAuth: []
  - SessionCookie: []
tags:
  - name: Discovery
    description: API discovery and health
  - name: Install
    description: First-run browser install workflow
  - name: Integrations
    description: External provider callbacks and integration endpoints
  - name: Auth
    description: Browser authentication
  - name: Runs
    description: Run management operations
  - name: Automations
    description: Server-managed automation definitions and automation-triggered runs
  - name: Environments
    description: Server-managed execution environment catalog
  - name: MCP Servers
    description: >-
      Server-managed MCP server definitions referenced by id from workflow
      configs
  - name: Sandboxes
    description: Provider-backed sandbox inventory
  - name: Sessions
    description: Ask Fabro sessions bound to runs
  - name: Human-in-the-Loop
    description: Questions, answers, and steering for runs
  - name: Run Outputs
    description: Files produced by runs
  - name: Run Internals
    description: Internal run details (stages, turns, context, configuration)
  - name: Workflows
    description: Workflow definitions and execution
  - name: Workflow Versions
    description: Immutable, content-addressed workflow packages
  - name: Usage
    description: Token counts and costs
  - name: Insights
    description: SQL query editor and history
  - name: Models
    description: Available LLM models
  - name: Completions
    description: Single-turn LLM completions
  - name: Settings
    description: Platform configuration
  - name: System
    description: Server runtime, maintenance, and event streaming
paths:
  /api/v1/environments:
    post:
      tags:
        - Environments
      summary: Create environment
      description: >
        Creates a server-owned environment definition in the environment
        catalog.

        REST environment requests only accept inline Dockerfile content; local

        Dockerfile paths are supported by workflow/settings files but rejected

        by this API.
      operationId: createEnvironment
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateEnvironmentRequest'
      responses:
        '201':
          description: Environment created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Environment'
        '400':
          description: Malformed JSON request body
          headers:
            x-request-id:
              $ref: '#/components/headers/XRequestId'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '409':
          description: Environment id already exists
          headers:
            x-request-id:
              $ref: '#/components/headers/XRequestId'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '422':
          description: Environment failed domain validation
          headers:
            x-request-id:
              $ref: '#/components/headers/XRequestId'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '500':
          description: Environment store operation failed
          headers:
            x-request-id:
              $ref: '#/components/headers/XRequestId'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
components:
  schemas:
    CreateEnvironmentRequest:
      description: Request body for creating a server-managed environment.
      type: object
      additionalProperties: false
      required:
        - id
        - provider
        - image
        - resources
        - network
        - lifecycle
        - labels
        - env
      properties:
        id:
          type: string
          pattern: ^[a-z0-9][a-z0-9-]{0,62}$
          example: docker
        provider:
          $ref: '#/components/schemas/SandboxProviderKind'
        cwd:
          type:
            - string
            - 'null'
          description: >-
            Local-provider command working directory for this environment.
            Docker and Daytona ignore this value.
          example: /srv/fabro/workspaces/team-a
        image:
          $ref: '#/components/schemas/EnvironmentApiImageSettings'
        resources:
          $ref: '#/components/schemas/EnvironmentResourcesSettings'
        network:
          $ref: '#/components/schemas/EnvironmentNetworkSettings'
        lifecycle:
          $ref: '#/components/schemas/EnvironmentLifecycleSettings'
        labels:
          $ref: '#/components/schemas/StringMap'
        env:
          type: object
          additionalProperties:
            $ref: '#/components/schemas/InterpString'
    Environment:
      description: Public server-managed environment definition.
      type: object
      additionalProperties: false
      required:
        - id
        - revision
        - provider
        - image
        - resources
        - network
        - lifecycle
        - labels
        - env
      properties:
        id:
          type: string
          pattern: ^[a-z0-9][a-z0-9-]{0,62}$
          example: docker
        revision:
          type: string
          pattern: ^[0-9a-f]{64}$
          description: Stable revision used with `If-Match` for optimistic concurrency.
          example: 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
        provider:
          $ref: '#/components/schemas/SandboxProviderKind'
        cwd:
          type:
            - string
            - 'null'
          description: >-
            Local-provider command working directory for this environment.
            Docker and Daytona ignore this value.
          example: /srv/fabro/workspaces/team-a
        image:
          $ref: '#/components/schemas/EnvironmentApiImageSettings'
        resources:
          $ref: '#/components/schemas/EnvironmentResourcesSettings'
        network:
          $ref: '#/components/schemas/EnvironmentNetworkSettings'
        lifecycle:
          $ref: '#/components/schemas/EnvironmentLifecycleSettings'
        labels:
          $ref: '#/components/schemas/StringMap'
        env:
          type: object
          additionalProperties:
            $ref: '#/components/schemas/InterpString'
    ErrorResponse:
      description: Standard error response containing one or more error entries.
      type: object
      required:
        - errors
      properties:
        errors:
          type: array
          description: List of error entries.
          items:
            $ref: '#/components/schemas/ErrorResponseEntry'
        request_id:
          type: string
          format: uuid
          description: >-
            Server-generated request identifier; matches the x-request-id
            response header.
        leftover_env_keys:
          type: array
          description: >-
            Optional list of runtime env keys that were written before an
            install failure. Currently populated by `POST /install/finish`
            failure responses only.
          items:
            type: string
        removed_env_keys:
          type: array
          description: >-
            Optional list of runtime env keys that were actually removed before
            an install failure. Currently populated by `POST /install/finish`
            failure responses only.
          items:
            type: string
    SandboxProviderKind:
      description: |
        Sandbox provider kind. `local`, `docker`, and `daytona` are bundled
        with the server; any other value names a sandbox-driver plugin
        configured under `server.sandbox.providers.<kind>`.
      type: string
      pattern: ^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$
      example: docker
    EnvironmentApiImageSettings:
      description: >-
        REST-safe environment image settings. Dockerfile sources are
        inline-only; local paths are rejected by the REST API.
      type: object
      additionalProperties: false
      required:
        - docker
        - dockerfile
      properties:
        docker:
          type:
            - string
            - 'null'
        dockerfile:
          oneOf:
            - $ref: '#/components/schemas/EnvironmentApiDockerfileSourceInline'
            - type: 'null'
    EnvironmentResourcesSettings:
      type: object
      required:
        - cpu
        - memory
        - disk
      properties:
        cpu:
          type:
            - integer
            - 'null'
          format: int32
        memory:
          type:
            - string
            - 'null'
        disk:
          type:
            - string
            - 'null'
    EnvironmentNetworkSettings:
      type: object
      required:
        - mode
        - allow
      properties:
        mode:
          $ref: '#/components/schemas/EnvironmentNetworkMode'
        allow:
          type: array
          items:
            type: string
    EnvironmentLifecycleSettings:
      type: object
      required:
        - preserve
        - stop_on_terminal
        - auto_stop
      properties:
        preserve:
          type: boolean
        stop_on_terminal:
          type: boolean
        auto_stop:
          type:
            - string
            - 'null'
    StringMap:
      type: object
      additionalProperties:
        type: string
    InterpString:
      description: Config string that can contain typed interpolation tokens.
      type: string
    ErrorResponseEntry:
      description: A single error entry in an error response.
      type: object
      required:
        - status
        - title
        - detail
      properties:
        status:
          type: string
          description: HTTP status code as a string.
          example: '404'
        title:
          type: string
          description: Short error classification.
          example: Not Found
        detail:
          type: string
          description: Human-readable error description.
          example: Run not found.
        code:
          type: string
          description: Optional machine-readable error code for structured client handling.
          example: access_token_expired
        request_id:
          type: string
          format: uuid
          description: >-
            Server-generated request identifier; matches the x-request-id
            response header.
        meta:
          type: object
          additionalProperties: true
          description: >-
            Optional structured details specific to the error `code`, for
            clients that act on them. Each code documents the members it sets.
    EnvironmentApiDockerfileSourceInline:
      type: object
      additionalProperties: false
      required:
        - type
        - value
      properties:
        type:
          type: string
          enum:
            - inline
        value:
          type: string
    EnvironmentNetworkMode:
      type: string
      enum:
        - allow_all
        - block
        - cidr_allow_list
  headers:
    XRequestId:
      description: >
        Server-generated request identifier emitted on every response and
        referenced on standard error responses for correlating client errors
        with server logs.
      schema:
        type: string
        format: uuid
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: opaque
      description: >
        Raw dev token passed as `Authorization: Bearer fabro_dev_...` when
        `server.auth.methods` includes `dev-token`.
    SessionCookie:
      type: apiKey
      in: cookie
      name: __fabro_session
      description: >
        Private session cookie issued after a successful web login. The server
        verifies and decodes the cookie before authenticating the request.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.