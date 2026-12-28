# Postiz + n8n + Ollama Architecture

This stack provides a decoupled automation system for social content generation, approval, scheduling, and telemetry normalization.

## Components

- Postiz single app service
- PostgreSQL and Redis for Postiz state
- Temporal for workflow durability
- n8n for orchestration and webhook approval loops
- Ollama for local content generation and analysis
- Etsy API v3 for listing and draft automation
- ntfy for human approval notifications

## Runtime Topology

```mermaid
flowchart LR
  Etsy[Etsy API v3] --> n8n[n8n]
  n8n --> Ollama[Ollama Local LLM]
  n8n --> Ntfy[ntfy Approval]
  n8n --> Postiz[Postiz App]
  Postiz --> PG[(PostgreSQL)]
  Postiz --> Redis[(Redis)]
  Postiz --> Temporal[Temporal]
  n8n --> Meta[Meta Graph API]
  n8n --> Pinterest[Pinterest v5 API]
```

## Sequence: Workflow A Generator

```mermaid
sequenceDiagram
  autonumber
  participant Cron as n8n Schedule Trigger
  participant Etsy as Etsy API
  participant LLM as Ollama
  participant T as ntfy

  Cron->>Etsy: GET active listings
  Etsy-->>Cron: Listing payload
  Cron->>Cron: Pick a listing not used recently
  Cron->>LLM: Generate caption draft
  LLM-->>Cron: Draft content
  Cron->>Etsy: GET listing images
  Etsy-->>Cron: Main photo URL
  Cron->>T: Publish draft with a link to the Workflow B editor
```

Workflow A ends there. Tapping the notification opens the Workflow B editor with the
caption and photo prefilled; approving and scheduling happen in Workflow B.

## Sequence: Workflow B Listener + Media Gate

```mermaid
sequenceDiagram
  autonumber
  participant U as Reviewer Browser
  participant B as n8n Workflow B
  participant P as Postiz Public API

  U->>B: GET editor webhook (token + caption from the ntfy link)
  B->>P: GET /api/public/v1/integrations
  P-->>B: Enabled channels
  B-->>U: HTML edit form with channel checkboxes
  U->>B: POST caption + media URL + time + channels
  B->>B: Validate token, media URL, time, channels
  B->>P: POST /api/public/v1/upload-from-url
  P-->>B: Hosted media id + path
  B->>P: POST /api/public/v1/posts type=schedule
  P-->>B: postId per channel
  B-->>U: Scheduled confirmation page
```

## Sequence: Etsy Draft Creator Utility

```mermaid
sequenceDiagram
  autonumber
  participant Script as etsy-draft-creator.js
  participant Etsy as Etsy API

  Script->>Etsy: POST /v3/application/shops/{shop_id}/listings state=draft
  Etsy-->>Script: listing_id
  Script->>Etsy: POST /v3/application/shops/{shop_id}/listings/{listing_id}/images
  Etsy-->>Script: upload ok
  Script->>Etsy: PATCH /v3/application/shops/{shop_id}/listings/{listing_id} state=active
  Etsy-->>Script: listing active
```

## Data Rules and Constraints

- n8n workflows are split into two separate templates to avoid double-trigger constraints.
- Post publishing must pass through Postiz upload validation first.
- Local filesystem media paths and unverified external URLs are rejected for scheduling handoff.
- Analytics normalization runs before LLM prompt tuning and KPI reporting.

## Normalization Math

Instagram hourly correction:

$$
 h_{local} = (h_{api} + \Delta t_{local}) \bmod 24
$$

Pinterest organic CTR:

$$
 CTR = \left(\frac{OutboundClicks}{Impressions}\right) \times 100\%
$$
