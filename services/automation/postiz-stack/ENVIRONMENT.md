# Environment Contract

This file defines the full variable contract for the Postiz automation stack.

## Core host variables

- TZ: Host timezone, used by all services and scheduling logic.
- HOST_HOSTNAME: Unraid host display name.
- DOMAIN: Base domain used by Traefik host rules.
- APPDATA_PATH: Unraid persistent volume base path.

## Postiz service variables

- POSTIZ_JWT_SECRET: JWT signing secret for Postiz authentication.
- POSTIZ_DB_NAME: Postiz database name.
- POSTIZ_DB_USER: Postiz database user.
- POSTIZ_DB_PASSWORD: Postiz database password.
- POSTIZ_TEMPORAL_DB_NAME: Temporal schema database name.
- POSTIZ_HEALTH_PATH: Single Postiz app health endpoint path.

## n8n variables

- N8N_ENCRYPTION_KEY: Credential encryption key.

## Runtime workflow variables

- ETSY_SHOP_ID: Etsy shop identifier.
- ETSY_CLIENT_ID: Etsy app keystring (first half of the x-api-key value).
- ETSY_SHARED_SECRET: Etsy app shared secret. Etsy requires `x-api-key: keystring:shared_secret`.
- ETSY_ACCESS_TOKEN: Etsy OAuth bearer token.
- POSTIZ_NTFY_TOPIC: ntfy topic for approval notifications (default `homelab-postiz`). Passed to n8n as `NTFY_TOPIC`.
- POSTIZ_NTFY_TOKEN: ntfy access token with write access to that topic. Passed to n8n as `NTFY_TOKEN`.
- POSTIZ_BASE_URL: Internal URL for the single Postiz app service from n8n.
- POSTIZ_API_KEY: Postiz public API key (Postiz > Settings > Developers > Public API). Workflow B sends it as the raw `Authorization` header.
- POSTIZ_APPROVAL_TOKEN: Long random string. Workflow B's editor and submit webhooks reject requests without it; Workflow A puts it in the ntfy link. Passed to n8n as `APPROVAL_TOKEN`. Generate one with `openssl rand -hex 24`.
- OLLAMA_BASE_URL: Internal URL for Ollama from n8n.

## ntfy approval notifications

Workflow A posts each draft to the self-hosted ntfy (`http://ntfy:80` over
`monitoring_net`). Tapping the notification opens the Workflow B editor.
The `homelab-*` ACL from the Alertmanager setup already covers the default topic, so
only a token is needed:

```
docker exec ntfy ntfy token add --label=n8n-postiz alerts   # prints tk_...
```

Put it in the root `.env` as `POSTIZ_NTFY_TOKEN`, then subscribe to `homelab-postiz`
in the ntfy app.

## Workflow B: review and schedule

Tapping the ntfy notification opens `https://n8n.<domain>/webhook/postiz-approval-editor`
with the generated caption, the listing's main Etsy photo and a default time (tomorrow at
10:00 local) prefilled. The form lists the enabled channels from Postiz;
on submit, Workflow B uploads the media URL to Postiz (`POST /api/public/v1/upload-from-url`)
and schedules one post per selected channel (`POST /api/public/v1/posts`).

The notification also has an **Approve & schedule** button. It posts the draft straight to
Workflow B without opening the form: every enabled Postiz channel, tomorrow at 10:00 local,
caption and photo as generated. The button is left off when no listing photo was found.
Workflow B sends a follow-up ntfy notification saying whether the post was scheduled, and why
not if it wasn't.

- The media URL must be publicly reachable; Postiz fetches it and rejects private addresses.
- The schedule time is entered in the n8n container's timezone (`TZ`) and converted to UTC.
- Provider settings are filled in for Instagram, X, Facebook and Pinterest (Pinterest needs a
  board ID, asked for in the form). Other channel types are sent with only their type and may
  be rejected by Postiz if they need more settings.
- Both webhooks are reachable without an n8n login, so `POSTIZ_APPROVAL_TOKEN` must be set.
  With it unset, every request is refused.

## Ollama model for caption generation

Workflow A (`workflows/workflow_a_cron_generator.json`) calls the shared `ollama`
service with `gemma4:12b-it-qat`. Pull it once before the first run:

```
docker exec ollama ollama pull gemma4:12b-it-qat
```

Use the `-it-qat` tag (7.2 GB), not the default `gemma4:12b` (8.0 GB). Sampling
options and `think: false` are set in the workflow's **Prepare Ollama Body** node.

The model does not fit entirely on the 8 GB GPU: Ollama places 42 of 49 layers on
the card (`ollama ps` shows about `2%/98% CPU/GPU`) even when nothing else is using
it. The CPU part is why the request sets `num_thread: 8`, matching the Ollama
container's 8-CPU limit. With Ollama's default of 24 threads the same request
measured 6.3 tokens/s; with 8 it measured 13.0. Keep the two in step if the limit changes.

## Etsy draft creator script variables

- ETSY_API_BASE_URL: Etsy API base URL.
- ETSY_LISTING_QUANTITY: Draft listing quantity.
- ETSY_LISTING_TITLE: Draft listing title.
- ETSY_LISTING_DESCRIPTION: Draft listing description.
- ETSY_LISTING_PRICE: Draft listing price.
- ETSY_WHO_MADE: Etsy who_made enum value.
- ETSY_WHEN_MADE: Etsy when_made enum value.
- ETSY_TAXONOMY_ID: Etsy taxonomy ID.
- ETSY_SHIPPING_PROFILE_ID: Etsy shipping profile ID.
- ETSY_LISTING_IMAGE_PATH: Local path used for uploadListingImage.
- DRY_RUN: true or false dry-run execution mode.

## Social provider apps

Postiz needs these to connect channels. An empty value makes the provider reject the login
(Facebook shows "Invalid App ID"). Recreate the postiz container after changing them.

- META_APP_ID: Meta app ID, passed to Postiz as FACEBOOK_APP_ID. Used for Facebook Pages and for Instagram linked to a Page.
- META_APP_SECRET: Meta app secret, passed to Postiz as FACEBOOK_APP_SECRET.
- INSTAGRAM_APP_ID: Instagram app ID, only for the Instagram standalone channel.
- INSTAGRAM_APP_SECRET: Instagram app secret, only for the Instagram standalone channel.
- PINTEREST_CLIENT_ID: Pinterest client ID.
- PINTEREST_CLIENT_SECRET: Pinterest client secret.

Postiz builds its redirect URIs from FRONTEND_URL. Register the ones you use with the provider:

- https://postiz.DOMAIN/integrations/social/facebook
- https://postiz.DOMAIN/integrations/social/instagram
- https://postiz.DOMAIN/integrations/social/instagram-standalone
- https://postiz.DOMAIN/integrations/social/pinterest

## Suggested baseline values

The generated local reference file is available at services/automation/postiz-stack/.env.example in your working directory for quick bootstrap values.
