# OpenClaw Operator

A lightweight monitoring and dispatch service that watches email and calendar sources and emits structured trigger packets for the ANX agent architecture.

This repo is a utility. It performs sensing and signaling. It does not execute business work.

## What it does

- Monitors inbox and calendar sources (Gmail, IMAP, Google Calendar)
- Detects actionable events (new messages, labels, calendar changes)
- Classifies events into trigger types
- Applies dedupe and rate limits to prevent double firing
- Enforces confirmation gating for high privilege actions
- Emits trigger packets into an inbound queue for OCS routing

## What it does not do

- Does not run product deployments
- Does not modify legal or finance documents directly
- Does not send invoices
- Does not change production systems
- Does not store raw passwords in configs

Execution happens inside the ANX agent org after OCS routes a trigger.

## Architecture

Sources → Connectors → Router → Policy Gate → Queue Out

- Connectors: Gmail, IMAP, Google Calendar
- Router: maps subjects, senders, labels, and calendar titles into trigger types
- Policy Gate: confirmation required for high privilege triggers
- Queue Out: writes one JSON file per trigger into an inbound queue (folder based by default)

## Trigger packet (v1)

Each trigger is a single JSON file written to the outbound queue.

Fields (minimum):
- id
- source (gmail | imap | gcal)
- source_message_id
- timestamp_utc
- actor
- subject
- snippet
- labels
- trigger_type
- route_to
- payload
- dedupe_key
- required_confirmation

## Routing rules (v1)

Email subject prefixes:
- ANX: routes to OCS intake
- INVOICE: routes to FINOPS and requires communications log mission
- CONTRACT: routes to LEGOPS
- DEPLOY: routes to RELOPS and requires a QA gate
- DATA ROOM: routes to OPS + RESOPS
- BUG: routes to ENGDEL and requires regression gate

Calendar title prefixes:
- ANX REVIEW: creates weekly review bundle
- CLIENT CALL: creates a prep pack mission 24 hours before

These rules live in `routing/ROUTING_MAP.yml`.

## Security model

- OAuth tokens only for Gmail and Google Calendar
- IMAP uses app passwords only if OAuth is unavailable
- Tokens and secrets are never printed to logs
- High privilege triggers require explicit confirmation
  - Operator emits a draft mission trigger
  - Execution requires an approval reply: `APPROVE MISSION <id>`

Policy lives in `policy/SECURITY_POLICY.md`.

## Deployment

Designed to run as a long lived service inside an Ubuntu VM.

- systemd unit template: `deploy/systemd/openclaw-operator.service`
- config file: `config/config.yml`
- state store: sqlite in `state/openclaw.db`

## Quick start

1. Configure connectors in `config/config.yml`
2. Configure routing in `routing/ROUTING_MAP.yml`
3. Start the operator as a service (systemd template included)
4. Verify triggers are written to the outbound queue

## Repo layout

- connectors/        Source integrations (gmail, imap, gcal)
- routing/           Trigger schema and routing map
- policy/            Confirmation gates, allowlists, rate limits
- queue/             Queue adapters (folder now, redis later)
- deploy/            systemd unit, runbooks
- config/            Example configuration files
- state/             Local state store (sqlite)
- docs/              Operational notes

## License

Internal utility for ANX operations.
