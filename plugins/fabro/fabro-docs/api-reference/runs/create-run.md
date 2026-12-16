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

# Create Run

> Creates a new workflow run in `submitted` status from an immutable workflow-version intent. Creation does not start or schedule the run.

Failures return the standard error body. The endpoint responds `404` (`workflow_version_not_found`, `environment_not_found`), `422` (`run_intent_invalid`, `target_invalid`, `target_environment_unsupported`, `pull_request_environment_unsupported`, `workflow_version_unusable`, `run_compile_invalid`), `503` (`integration_unavailable`), or `500` (`workflow_version_store_error`, `credential_store_error`, `variable_store_error`, `run_persistence_failed`).



## OpenAPI

````yaml /api-reference/fabro-api.yaml post /api/v1/runs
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
  /api/v1/runs:
    post:
      tags:
        - Runs
      summary: Create Run
      description: >-
        Creates a new workflow run in `submitted` status from an immutable
        workflow-version intent. Creation does not start or schedule the run.


        Failures return the standard error body. The endpoint responds `404`
        (`workflow_version_not_found`, `environment_not_found`), `422`
        (`run_intent_invalid`, `target_invalid`,
        `target_environment_unsupported`,
        `pull_request_environment_unsupported`, `workflow_version_unusable`,
        `run_compile_invalid`), `503` (`integration_unavailable`), or `500`
        (`workflow_version_store_error`, `credential_store_error`,
        `variable_store_error`, `run_persistence_failed`).
      operationId: createRun
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RunIntent'
      responses:
        '201':
          description: Run created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Run'
        '400':
          description: Invalid JSON
          headers:
            x-request-id:
              $ref: '#/components/headers/XRequestId'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
components:
  schemas:
    RunIntent:
      description: >-
        A request to create, but not start, one run from an immutable workflow
        version and an explicit workspace target.
      type: object
      additionalProperties: false
      required:
        - workflow_version_id
        - target
        - args
      properties:
        workflow_version_id:
          $ref: '#/components/schemas/WorkflowVersionId'
        target:
          $ref: '#/components/schemas/RunTarget'
        args:
          $ref: '#/components/schemas/RunIntentArgs'
        environment_id:
          type: string
          description: Server environment catalog ID. Omission selects `default`.
        parent_id:
          type: string
          description: Optional orchestration parent run ID.
        title:
          type: string
          maxLength: 100
          description: Optional explicit run title, normalized by the server.
        goal:
          type: string
          description: Optional inline goal override.
    Run:
      description: Canonical public run shape.
      type: object
      required:
        - id
        - title
        - goal
        - workflow
        - automation
        - repository
        - created_by
        - origin
        - labels
        - lifecycle
        - sandbox
        - models
        - source_directory
        - timestamps
        - timing
        - usage
        - size
        - ask_fabro
        - diff
        - pull_request
        - current_question
        - superseded_by
        - retried_from
        - links
        - children_count
      properties:
        id:
          type: string
        parent_id:
          type:
            - string
            - 'null'
          description: Current orchestration parent run ID, if linked.
        children_count:
          type: integer
          format: uint64
          minimum: 0
          description: >-
            Number of runs currently linked to this run as their orchestration
            parent.
        title:
          type: string
        goal:
          type: string
        workflow:
          $ref: '#/components/schemas/WorkflowRef'
        automation:
          oneOf:
            - $ref: '#/components/schemas/AutomationRef'
            - type: 'null'
        repository:
          oneOf:
            - $ref: '#/components/schemas/RepositoryRef'
            - type: 'null'
        created_by:
          $ref: '#/components/schemas/Principal'
        origin:
          $ref: '#/components/schemas/RunOrigin'
        labels:
          type: object
          additionalProperties:
            type: string
        lifecycle:
          $ref: '#/components/schemas/RunLifecycle'
        sandbox:
          oneOf:
            - $ref: '#/components/schemas/RunSandbox'
            - type: 'null'
        models:
          type: array
          items:
            $ref: '#/components/schemas/RunModel'
        source_directory:
          type:
            - string
            - 'null'
        timestamps:
          $ref: '#/components/schemas/RunTimestamps'
        timing:
          oneOf:
            - $ref: '#/components/schemas/RunTiming'
            - type: 'null'
          description: |
            Run-level timing rollup. Wall time is the run's clock duration;
            active timing sums work across stage visits.
        usage:
          $ref: '#/components/schemas/Usage'
          description: >-
            The run's usage summed across every stage visit so far: the
            conclusion's total once the run ended, else the sum of the stages'.
        size:
          $ref: '#/components/schemas/RunSize'
        ask_fabro:
          $ref: '#/components/schemas/AskFabro'
        diff:
          oneOf:
            - $ref: '#/components/schemas/DiffSummary'
            - type: 'null'
        pull_request:
          oneOf:
            - $ref: '#/components/schemas/PullRequestLink'
            - type: 'null'
        current_question:
          oneOf:
            - $ref: '#/components/schemas/InterviewQuestionRecord'
            - type: 'null'
        superseded_by:
          type:
            - string
            - 'null'
          description: Run ID that superseded this run via rewind, if any.
        retried_from:
          type:
            - string
            - 'null'
          description: Source run ID when this run was created by manual retry.
        links:
          $ref: '#/components/schemas/RunLinks'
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
    WorkflowVersionId:
      description: >-
        SHA-256 identity of validated canonical workflow-version bytes. Hex
        input is case-insensitive; Fabro emits the canonical lowercase form.
      type: string
      pattern: ^[0-9A-Fa-f]{64}$
      example: 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
    RunTarget:
      description: Workspace content and location requested for a run.
      oneOf:
        - $ref: '#/components/schemas/GitRunTarget'
        - $ref: '#/components/schemas/NoneRunTarget'
        - $ref: '#/components/schemas/FolderRunTarget'
      discriminator:
        propertyName: kind
        mapping:
          git: '#/components/schemas/GitRunTarget'
          none: '#/components/schemas/NoneRunTarget'
          folder: '#/components/schemas/FolderRunTarget'
    RunIntentArgs:
      description: Structured run overrides accepted by workflow-version creation.
      type: object
      additionalProperties: false
      properties:
        model:
          type: string
        provider:
          type: string
          description: LLM provider; this does not select the sandbox environment.
        inputs:
          type: object
          additionalProperties:
            anyOf:
              - type: string
              - type: number
              - type: integer
              - type: boolean
        labels:
          type: object
          additionalProperties:
            type: string
        dry_run:
          type: boolean
          description: >-
            Overrides `run.execution.mode`: true selects `dry_run`, false
            selects `normal`, and omission inherits the lower-precedence
            setting.
        auto_approve:
          type: boolean
          description: >-
            Overrides `run.execution.approval`: true selects `auto`, false
            selects `prompt`, and omission inherits the lower-precedence
            setting.
        preserve_sandbox:
          type: boolean
          description: >-
            Overrides `run.environment.lifecycle.preserve`; omission inherits
            the lower-precedence setting.
    WorkflowRef:
      type: object
      required:
        - slug
        - name
        - graph_name
        - node_count
        - edge_count
      properties:
        slug:
          type:
            - string
            - 'null'
        name:
          type:
            - string
            - 'null'
        graph_name:
          type:
            - string
            - 'null'
        node_count:
          type: integer
          format: int64
          description: Number of nodes in the workflow graph.
        edge_count:
          type: integer
          format: int64
          description: Number of edges in the workflow graph.
    AutomationRef:
      type: object
      required:
        - id
        - name
      properties:
        id:
          type: string
        name:
          type:
            - string
            - 'null'
        trigger_id:
          type:
            - string
            - 'null'
        workflow_source:
          description: Resolved workflow source for automation runs that declare one.
          oneOf:
            - $ref: '#/components/schemas/ResolvedAutomationGitWorkflowSource'
            - type: 'null'
    RepositoryRef:
      description: Durable repository metadata for a run.
      type: object
      required:
        - name
        - origin_url
        - provider
      properties:
        name:
          type: string
          example: fabro-sh/fabro
        origin_url:
          type:
            - string
            - 'null'
          example: https://github.com/fabro-sh/fabro.git
        provider:
          type: string
          enum:
            - github
            - git
            - unknown
    Principal:
      oneOf:
        - $ref: '#/components/schemas/PrincipalUser'
        - $ref: '#/components/schemas/PrincipalWorker'
        - $ref: '#/components/schemas/PrincipalWebhook'
        - $ref: '#/components/schemas/PrincipalSlack'
        - $ref: '#/components/schemas/PrincipalAgent'
        - $ref: '#/components/schemas/PrincipalSystem'
      discriminator:
        propertyName: kind
        mapping:
          user: '#/components/schemas/PrincipalUser'
          worker: '#/components/schemas/PrincipalWorker'
          webhook: '#/components/schemas/PrincipalWebhook'
          slack: '#/components/schemas/PrincipalSlack'
          agent: '#/components/schemas/PrincipalAgent'
          system: '#/components/schemas/PrincipalSystem'
    RunOrigin:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - api
    RunLifecycle:
      type: object
      required:
        - status
        - approval
        - pending_control
        - queue_position
        - error
        - archived
        - archived_at
      properties:
        status:
          $ref: '#/components/schemas/RunStatus'
        approval:
          oneOf:
            - $ref: '#/components/schemas/RunApproval'
            - type: 'null'
        pending_control:
          oneOf:
            - $ref: '#/components/schemas/RunControlAction'
            - type: 'null'
        queue_position:
          type:
            - integer
            - 'null'
        error:
          oneOf:
            - $ref: '#/components/schemas/RunError'
            - type: 'null'
        archived:
          type: boolean
        archived_at:
          type:
            - string
            - 'null'
          format: date-time
    RunSandbox:
      description: >-
        Sandbox lifecycle record for a run. A run can have a requested sandbox
        plan before it has an initialized sandbox instance.
      type: object
      required:
        - kind
        - plan
      properties:
        kind:
          $ref: '#/components/schemas/RunSandboxKind'
        plan:
          $ref: '#/components/schemas/RunSandboxPlan'
        instance:
          oneOf:
            - $ref: '#/components/schemas/RunSandboxInstance'
            - type: 'null'
          description: Present only when `kind` is `ready`.
        failure:
          oneOf:
            - $ref: '#/components/schemas/RunSandboxFailure'
            - type: 'null'
          description: Present only when `kind` is `failed`.
    RunModel:
      type: object
      required:
        - provider
        - name
      properties:
        provider:
          type:
            - string
            - 'null'
        name:
          type: string
    RunTimestamps:
      type: object
      required:
        - created_at
        - started_at
        - last_event_at
        - completed_at
      properties:
        created_at:
          type: string
          format: date-time
        started_at:
          type:
            - string
            - 'null'
          format: date-time
        last_event_at:
          type:
            - string
            - 'null'
          format: date-time
        completed_at:
          type:
            - string
            - 'null'
          format: date-time
    RunTiming:
      description: |
        Timing rollup for an entire run. Active fields sum work across stage
        visits, so `active_time_ms` can exceed `wall_time_ms` when parallel
        branches run concurrently.

        For a running run, stages still in flight contribute a live estimate
        rather than nothing, so wall and active both advance continuously.
        Unlike `StageTiming`, active is not clamped to wall here — concurrent
        branches can legitimately sum past run wall time.
      type: object
      required:
        - wall_time_ms
        - inference_time_ms
        - tool_time_ms
        - active_time_ms
      properties:
        wall_time_ms:
          type: integer
          format: uint64
          minimum: 0
          example: 420000
        inference_time_ms:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          example: 120000
        tool_time_ms:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          example: 60000
        active_time_ms:
          type: integer
          format: uint64
          minimum: 0
          description: Equals `inference_time_ms + tool_time_ms`.
          example: 180000
    Usage:
      description: >-
        lithos `Usage`: token counts and, when known, what they cost. `cost` is
        absent when there is no cost data, never zero. A sum has a cost only
        when every part that used tokens was priced; its `source` is the parts'
        shared source, or `application` when they differ.
      type: object
      required:
        - tokens
      properties:
        tokens:
          $ref: '#/components/schemas/TokenCounts'
        cost:
          $ref: '#/components/schemas/Cost'
    RunSize:
      type: string
      enum:
        - XS
        - S
        - M
        - L
        - XL
      description: Run size bucket derived from the run's current cost.
    AskFabro:
      description: Readiness and defaults for starting an Ask Fabro session on this run.
      type: object
      required:
        - available
        - unavailable_reason
        - default_model
      properties:
        available:
          type: boolean
        unavailable_reason:
          type:
            - string
            - 'null'
          enum:
            - no_sandbox
            - sandbox_not_ready
            - llm_unconfigured
            - null
        default_model:
          type:
            - string
            - 'null'
    DiffSummary:
      description: Cheap aggregate file and line counts for a run diff.
      type: object
      required:
        - files_changed
        - additions
        - deletions
      properties:
        files_changed:
          type: integer
          description: Total number of changed files, including binary files.
          example: 42
        additions:
          type: integer
          description: Total lines added across text files.
          example: 567
        deletions:
          type: integer
          description: Total lines deleted across text files.
          example: 234
    PullRequestLink:
      description: Minimal GitHub pull request link associated with a run.
      type: object
      required:
        - owner
        - repo
        - number
        - html_url
      properties:
        owner:
          type: string
          example: fabro-sh
        repo:
          type: string
          example: fabro
        number:
          type: integer
          example: 123
        html_url:
          type: string
          format: uri
          description: Computed GitHub web URL for the pull request.
          example: https://github.com/fabro-sh/fabro/pull/123
    InterviewQuestionRecord:
      description: Storage shape of an interview question recorded in the event log.
      type: object
      required:
        - id
        - text
        - stage
        - question_type
        - allow_freeform
      properties:
        id:
          type: string
        text:
          type: string
        stage:
          type: string
        question_type:
          $ref: '#/components/schemas/QuestionType'
        options:
          type: array
          items:
            $ref: '#/components/schemas/InterviewOption'
        allow_freeform:
          type: boolean
        timeout_seconds:
          type:
            - number
            - 'null'
          format: double
        context_display:
          type:
            - string
            - 'null'
        review_target:
          oneOf:
            - $ref: '#/components/schemas/ReviewTarget'
            - type: 'null'
    RunLinks:
      type: object
      required:
        - web
      properties:
        web:
          type:
            - string
            - 'null'
          format: uri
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
    GitRunTarget:
      description: >-
        Public github.com repository target. The branch names the attached
        working branch. An optional tag selects a release at worker start, and
        an optional exact SHA is authoritative when both are present.
      type: object
      additionalProperties: false
      required:
        - kind
        - repo
        - branch
      properties:
        kind:
          type: string
          enum:
            - git
        repo:
          type: string
          description: GitHub repository slug in `owner/name` form.
          example: acme/my-app
        branch:
          type: string
          description: Required attached working branch name, preserved exactly.
          example: feature/foo
        tag:
          type: string
          minLength: 1
          description: >-
            Optional bare tag name. Prefixes such as `refs/tags/` and `tags/`
            are rejected. Without `sha`, the worker resolves this tag when the
            sandbox starts and fails if it is unavailable.
          example: v1.2.3
        sha:
          type: string
          pattern: ^[0-9A-Fa-f]{40}$
          description: >-
            Optional exact commit. The server lowercase-normalizes its syntax
            but does not resolve it, prove branch ancestry, or prove that it
            matches an accompanying tag. When present, this exact commit wins.
    NoneRunTarget:
      description: >-
        Empty workspace with no repository. Docker and Daytona accept this
        target and suppress cloning even when workflow settings enable it. Local
        environments reject it; Local scratch allocation is a separate future
        capability.
      type: object
      additionalProperties: false
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - none
    FolderRunTarget:
      description: >-
        Existing directory on the Fabro server, executed in place by a Local
        environment. The submitted path must be absolute and name an existing
        directory; Fabro resolves symlinks and persists its canonical UTF-8
        path. This target is intended for trusted single-tenant deployments.
        Docker and Daytona environments always reject it. This target does not
        add Local Git cloning or Local scratch workspaces. Folder runs execute
        in place without Fabro Git checkpoints, so fork and rewind are
        unavailable.
      type: object
      additionalProperties: false
      required:
        - kind
        - path
      properties:
        kind:
          type: string
          enum:
            - folder
        path:
          type: string
          minLength: 1
          description: Absolute path on the Fabro server, not on the API caller's machine.
    ResolvedAutomationGitWorkflowSource:
      description: >-
        Workflow source coordinate and exact commit captured when an automation
        run was created. The requested selectors remain available for audit
        context while `resolved_sha` identifies the immutable source revision
        that supplied the workflow bytes.
      type: object
      additionalProperties: false
      required:
        - repo
        - branch
        - resolved_sha
      properties:
        repo:
          type: string
          description: GitHub repository slug in `owner/name` form.
        branch:
          type: string
          description: Required branch fallback and audit context.
        tag:
          type: string
          description: Optional tag requested by the automation.
        sha:
          type: string
          pattern: ^[0-9a-f]{40}$
          description: Optional exact commit requested by the automation.
        resolved_sha:
          type: string
          pattern: ^[0-9a-f]{40}$
          description: Exact lowercase Git commit that supplied the workflow bytes.
    PrincipalUser:
      type: object
      required:
        - kind
        - identity
        - login
        - auth_method
      properties:
        kind:
          type: string
          enum:
            - user
        identity:
          $ref: '#/components/schemas/IdpIdentity'
        login:
          type: string
        auth_method:
          $ref: '#/components/schemas/AuthMethod'
        avatar_url:
          type:
            - string
            - 'null'
    PrincipalWorker:
      type: object
      required:
        - kind
        - run_id
      properties:
        kind:
          type: string
          enum:
            - worker
        run_id:
          type: string
    PrincipalWebhook:
      type: object
      required:
        - kind
        - delivery_id
      properties:
        kind:
          type: string
          enum:
            - webhook
        delivery_id:
          type: string
    PrincipalSlack:
      type: object
      required:
        - kind
        - team_id
        - user_id
      properties:
        kind:
          type: string
          enum:
            - slack
        team_id:
          type: string
        user_id:
          type: string
        user_name:
          type:
            - string
            - 'null'
    PrincipalAgent:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - agent
        session_id:
          type:
            - string
            - 'null'
        parent_session_id:
          type:
            - string
            - 'null'
        model:
          type:
            - string
            - 'null'
    PrincipalSystem:
      type: object
      required:
        - kind
        - system_kind
      properties:
        kind:
          type: string
          enum:
            - system
        system_kind:
          $ref: '#/components/schemas/SystemActorKind'
    RunStatus:
      description: >
        Execution status of a run. Archive state is represented separately on
        `RunLifecycle.archived` so terminal status payloads remain intact.
      oneOf:
        - $ref: '#/components/schemas/RunStatusSubmitted'
        - $ref: '#/components/schemas/RunStatusPending'
        - $ref: '#/components/schemas/RunStatusRunnable'
        - $ref: '#/components/schemas/RunStatusStarting'
        - $ref: '#/components/schemas/RunStatusRunning'
        - $ref: '#/components/schemas/RunStatusBlocked'
        - $ref: '#/components/schemas/RunStatusPaused'
        - $ref: '#/components/schemas/RunStatusRemoving'
        - $ref: '#/components/schemas/RunStatusSucceeded'
        - $ref: '#/components/schemas/RunStatusFailed'
        - $ref: '#/components/schemas/RunStatusDead'
      discriminator:
        propertyName: kind
        mapping:
          submitted: '#/components/schemas/RunStatusSubmitted'
          pending: '#/components/schemas/RunStatusPending'
          runnable: '#/components/schemas/RunStatusRunnable'
          starting: '#/components/schemas/RunStatusStarting'
          running: '#/components/schemas/RunStatusRunning'
          blocked: '#/components/schemas/RunStatusBlocked'
          paused: '#/components/schemas/RunStatusPaused'
          removing: '#/components/schemas/RunStatusRemoving'
          succeeded: '#/components/schemas/RunStatusSucceeded'
          failed: '#/components/schemas/RunStatusFailed'
          dead: '#/components/schemas/RunStatusDead'
    RunApproval:
      description: >-
        Pre-execution approval state for runs that require one-time human
        approval.
      type: object
      required:
        - state
        - requested_at
        - decided_at
        - denial_reason
      properties:
        state:
          $ref: '#/components/schemas/RunApprovalState'
        requested_at:
          type: string
          format: date-time
        decided_at:
          type:
            - string
            - 'null'
          format: date-time
        denial_reason:
          type:
            - string
            - 'null'
    RunControlAction:
      description: Run control action requested by the API.
      type: string
      enum:
        - cancel
        - pause
        - unpause
    RunError:
      description: Error information for a failed run.
      type: object
      required:
        - message
      properties:
        message:
          type: string
          description: Error message.
          example: Stage 'apply-changes' exceeded maximum retries.
    RunSandboxKind:
      description: Lifecycle state for a run sandbox request.
      type: string
      enum:
        - planned
        - initializing
        - ready
        - failed
    RunSandboxPlan:
      description: Requested sandbox provider and base image/snapshot from run settings.
      type: object
      required:
        - provider
      properties:
        provider:
          $ref: '#/components/schemas/SandboxProviderKind'
        image:
          type:
            - string
            - 'null'
        snapshot:
          type:
            - string
            - 'null'
    RunSandboxInstance:
      description: Initialized sandbox provider and runtime metadata.
      type: object
      required:
        - provider
        - runtime
      properties:
        provider:
          $ref: '#/components/schemas/SandboxProviderKind'
        image:
          type:
            - string
            - 'null'
        snapshot:
          type:
            - string
            - 'null'
        runtime:
          $ref: '#/components/schemas/RunSandboxRuntime'
        ready_duration_ms:
          type:
            - integer
            - 'null'
          format: uint64
          minimum: 0
          description: How long the sandbox took to become ready, when recorded.
        retained:
          type:
            - boolean
            - 'null'
          description: |
            Whether the sandbox still exists after the run released it
            (kept, stopped or running) or was removed. Absent until the
            release.
    RunSandboxFailure:
      description: Sandbox initialization failure details.
      type: object
      required:
        - provider
        - error
        - causes
        - duration_ms
      properties:
        provider:
          type: string
          description: Provider reported by the sandbox initialization event.
        error:
          type: string
        causes:
          type: array
          items:
            type: string
        duration_ms:
          type: integer
          format: uint64
          minimum: 0
    TokenCounts:
      description: >
        lithos `TokenCounts`: five disjoint token buckets. Every token is
        counted in exactly one, so their plain sum is the total. `input`
        excludes cache reads and writes, while `output` excludes reasoning
        tokens when the provider reports them separately. A bucket that is
        absent reads as zero. `long_cache_write` is a subset of `cache_write`,
        not an additional bucket, and is omitted when zero.
      type: object
      properties:
        input:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: Prompt tokens that were neither read from nor written to a cache.
        output:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: Completion tokens that are not reasoning tokens.
        reasoning:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: Completion tokens spent on reasoning, priced at the output rate.
        cache_read:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: Prompt tokens served from a provider cache.
        cache_write:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: Prompt tokens written into a provider cache.
        long_cache_write:
          type: integer
          format: uint64
          minimum: 0
          default: 0
          description: >
            Of cache_write, tokens written with the provider's longer cache
            lifetime. Does not add to the total. Zero when no split is reported.
    Cost:
      description: 'lithos `Cost`: a USD amount in micros and where it came from.'
      type: object
      required:
        - usd_micros
        - source
      properties:
        usd_micros:
          type: integer
          format: uint64
          minimum: 0
        source:
          $ref: '#/components/schemas/CostSource'
    QuestionType:
      description: The interaction type of a human-in-the-loop question.
      type: string
      enum:
        - yes_no
        - multiple_choice
        - multi_select
        - freeform
        - confirmation
    InterviewOption:
      description: Option stored with an interview question in the event log.
      type: object
      required:
        - key
        - label
      properties:
        key:
          type: string
          description: Machine-readable option key used when submitting an answer.
        label:
          type: string
          description: Human-readable label displayed to the user.
        description:
          type:
            - string
            - 'null'
          description: Optional untrusted model-authored option description for display.
        preview:
          type:
            - string
            - 'null'
          description: >-
            Optional untrusted model-authored option preview captured for
            clients.
    ReviewTarget:
      description: >-
        A validated external resource presented as the primary subject of a
        human review question.
      type: object
      required:
        - label
        - url
        - kind
      properties:
        label:
          type: string
          minLength: 1
          maxLength: 200
          description: Human-readable link label.
          example: Quarry review exercise
        url:
          type: string
          format: uri
          minLength: 1
          maxLength: 2048
          description: Absolute HTTP or HTTPS URL opened by the reviewer.
          example: https://quarry.lithos.computer/tmp/0123456789abcdef0123456789abcdef
        kind:
          $ref: '#/components/schemas/ReviewTargetKind'
    IdpIdentity:
      type: object
      required:
        - issuer
        - subject
      properties:
        issuer:
          type: string
        subject:
          type: string
    AuthMethod:
      description: Runtime user authentication method.
      type: string
      enum:
        - github
        - dev_token
    SystemActorKind:
      type: string
      enum:
        - engine
        - watchdog
        - timeout
    RunStatusSubmitted:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - submitted
    RunStatusPending:
      type: object
      required:
        - kind
        - reason
      properties:
        kind:
          type: string
          enum:
            - pending
        reason:
          $ref: '#/components/schemas/PendingReason'
    RunStatusRunnable:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - runnable
    RunStatusStarting:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - starting
    RunStatusRunning:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - running
    RunStatusBlocked:
      type: object
      required:
        - kind
        - blocked_reason
      properties:
        kind:
          type: string
          enum:
            - blocked
        blocked_reason:
          $ref: '#/components/schemas/BlockedReason'
    RunStatusPaused:
      type: object
      required:
        - kind
        - prior_block
      properties:
        kind:
          type: string
          enum:
            - paused
        prior_block:
          oneOf:
            - $ref: '#/components/schemas/BlockedReason'
            - type: 'null'
    RunStatusRemoving:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - removing
    RunStatusSucceeded:
      type: object
      required:
        - kind
        - reason
      properties:
        kind:
          type: string
          enum:
            - succeeded
        reason:
          $ref: '#/components/schemas/SuccessReason'
    RunStatusFailed:
      type: object
      required:
        - kind
        - reason
      properties:
        kind:
          type: string
          enum:
            - failed
        reason:
          $ref: '#/components/schemas/FailureReason'
    RunStatusDead:
      type: object
      required:
        - kind
      properties:
        kind:
          type: string
          enum:
            - dead
    RunApprovalState:
      description: State of a run's pre-execution approval request.
      type: string
      enum:
        - pending
        - approved
        - denied
    SandboxProviderKind:
      description: |
        Sandbox provider kind. `local`, `docker`, and `daytona` are bundled
        with the server; any other value names a sandbox-driver plugin
        configured under `server.sandbox.providers.<kind>`.
      type: string
      pattern: ^[a-z0-9]([a-z0-9-]{0,62}[a-z0-9])?$
      example: docker
    RunSandboxRuntime:
      type: object
      required:
        - id
        - working_directory
        - repo_cloned
        - clone_origin_url
        - clone_branch
      properties:
        id:
          type: string
        working_directory:
          type: string
        repo_cloned:
          type:
            - boolean
            - 'null'
        clone_origin_url:
          type:
            - string
            - 'null'
        clone_branch:
          type:
            - string
            - 'null'
        workspace_root:
          type:
            - string
            - 'null'
        repos_root:
          type:
            - string
            - 'null'
        primary_repo_path:
          type:
            - string
            - 'null'
        primary_repo_link:
          type:
            - string
            - 'null'
    CostSource:
      type: string
      description: >
        Where a cost came from: `catalog` (estimated from catalog prices),
        `provider` (the provider's own reported cost), or `application` (a sum
        the caller assembled from differently sourced parts).
      enum:
        - catalog
        - provider
        - application
    ReviewTargetKind:
      description: The type of resource presented for human review.
      type: string
      enum:
        - document
    PendingReason:
      description: Reason a pre-execution run is pending instead of runnable.
      type: string
      enum:
        - approval_required
    BlockedReason:
      description: Specific reason a run is blocked on external intervention.
      type: string
      enum:
        - human_input_required
    SuccessReason:
      description: Reason attached to a successful terminal run status.
      type: string
      enum:
        - completed
        - partial_success
    FailureReason:
      description: Reason attached to a failed terminal run status.
      type: string
      enum:
        - workflow_error
        - publish_failed
        - cancelled
        - approval_denied
        - terminated
        - transient_infra
        - budget_exhausted
        - launch_failed
        - bootstrap_failed
        - sandbox_init_failed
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