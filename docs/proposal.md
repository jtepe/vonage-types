# Proposal: SMS and RCS wire types for `vonage_types`

**Scope:** Model the v1 JSON exchanged between an application and the Telekom Messages API so a development mock can accept the same requests and emit the same responses and callbacks as production. The crate provides types, not an HTTP client or mock server.

**Reference:** Telekom’s [Messages overview](https://docs.developer.telekom.com/en/messages/overview?source=messages), [API reference](https://docs.developer.telekom.com/en/api/messages), and [downloadable OpenAPI specification](https://docs.developer.telekom.com/api/v1/developer/api/file/messages?format=json&vendorId=deutsche-telekom), version **1.22.0**. Rust names below are proposed; JSON field names and discriminator values are wire names.

## Four contracts

| Contract | Direction | Proposed payload | Success response |
| --- | --- | --- | --- |
| `POST /v1/messages` | Application → API | `SendMessageRequest` (SMS or RCS) | `202` with `MessageAccepted`: required `message_uuid`, optional `workflow_id` |
| Message-status webhook | API → application | `MessageStatusEvent` (SMS or RCS) | `200`, no response payload needed |
| Inbound-message webhook | API → application | `InboundRcsMessage` | `200`, no response payload needed |
| `PATCH /v1/messages/{message_uuid}` | Application → API | `MessageUuid` path value and `UpdateRcsMessageRequest` body | `202`, no response body |

A delivery report is an observation from the API; an update is a command sent to the API. Keep their types separate. Likewise, accepting a send does not imply delivery: the mock must be able to return `202` and later report rejection for the same UUID.

## Outbound SMS and RCS

Discriminate requests first by `channel` and then by `message_type`, preserving the flat JSON envelope. Prefer channel-specific payloads over a struct full of optional fields: an SMS carousel or an RCS card message without its card should not be constructible.

- **Addressing and options:** Require `to`, `from`, `channel`, and `message_type`. Keep addresses as strings: recipients use international digits without `+` or `00`, but SMS senders can be alphanumeric and RCS senders are agent IDs. Support optional `client_ref`, `webhook_url`, `webhook_version`, `ttl`, `trusted_recipient`, and the deprecated `trusted_sender`. The URL overrides the **status** webhook for this send, not the inbound webhook. TTL bounds depend on the channel.
- **SMS:** Only `message_type: "text"`, with required `text`. Model optional `sms` settings: `encoding_type` (`text`, `unicode`, `auto`), `content_id`, `entity_id`, and `pool_id`.
- **RCS:** Support `text`, `image`, `video`, `file`, `card`, `carousel`, and `custom`. Media messages wrap a URL under the matching payload key, such as `image.url`. Keep `custom` an open JSON object rather than an arbitrary JSON scalar or a closed Rust schema.
- **Rich cards:** Model `RcsCard` with title, text, media URL, optional media presentation fields, and per-card suggestions. A carousel contains 2–10 cards. Preserve the documented `rcs` options: category, card orientation and image alignment, and carousel card width.
- **Suggestions:** Model `reply`, `dial`, `view_location`, `share_location`, `open_url`, `open_url_in_webview`, and `create_calendar_event` as tagged variants with text, postback data, and their action-specific fields. Allow suggestions on text messages, on individual cards (up to four), and at carousel level; do not add them to every media variant.
- **Failover:** Include ordered, non-recursive SMS/RCS fallback entries to support RCS with SMS fallback. Each entry describes an alternate message, not just an address. A send with failover can receive an opaque `workflow_id` in addition to its `message_uuid`.

## Delivery-status webhooks

Model a common envelope with `message_uuid`, `timestamp`, `channel`, `from`, `to`, and `status`. The published common webhook schema also requires `message_type`; verify its presence against real status fixtures before making deserialization strict. Support optional `client_ref`, failure `error`, `destination.network_code`, and failover `workflow` metadata.

| Channel | Reported statuses | Channel-specific fields |
| --- | --- | --- |
| SMS | `submitted`, `delivered`, `rejected`, `undeliverable` | Optional `usage` and `sms` segment report: `count_total`, segment timestamp/status, optional `error_code` |
| RCS | The same delivery statuses plus `read` | RCS agent as sender; no SMS segment report |

Preserve string-valued wire fields even when they look numeric: SMS `count_total`, workflow `items_number` and `items_total`, network codes, and usage price.

## Inbound RCS and message updates

When a customer sends an RCS message to the business’s RCS agent, the Telekom API notifies the application by sending an inbound-message webhook. The webhook travels **API → application**; its JSON fields describe the **customer → business** message: `from` is the customer’s phone number and `to` is the business’s RCS agent ID.

Use a separate inbound RCS payload family. Preserve `message_uuid`, `timestamp`, and optional `context_status`. Support `text`, `image`, `audio`, `video`, `vcard`, `file`, `location`, `reply`, and `button`. In particular, model `location.lat` / `long`, `reply.id` / `title`, and `button.payload` / `text`. This lets a test send an outbound suggestion and receive its `postback_data` in an inbound `button.payload`.

An update has its UUID in the path and only `status` in the body:

| Body | Meaning |
| --- | --- |
| `{"status":"read"}` | Mark an inbound RCS message as read |
| `{"status":"revoked"}` | Request revocation of an outbound RCS message, if possible |

Use a dedicated `RcsUpdateStatus`: `delivered` is not a command, and `revoked` is not listed as a normal delivery-report status. This operation does not edit message content.

## Shared types and compatibility

- Provide `MessageUuid`, an opaque `WorkflowId` (not a UUID), and a timestamp type compatible with the documented ISO-8601 string format.
- Provide an `ApiError` body with `type`, `title`, `instance`, optional `detail`, and optional `invalid_parameters` entries (`name`, `reason`). The crate describes the error; the mock decides when to return it.
- Target **v1 callback bodies**. The send schema also advertises `webhook_version: "v0.1"`. Recognizing this value does not mean implementing its callback format; the mock should not silently emit a v1 body when v0.1 was selected.
- Do not mechanically translate every OpenAPI `allOf`. For RCS status, a literal intersection of the common status enum and `read` admits no values. For card orientation the enum says `VERTICAl` while the example says `VERTICAL`. Use the pinned spec and representative Telekom fixtures to resolve discrepancies; serialize canonical outbound JSON and tolerate additional fields in received callbacks.

## Outside the crate

Exclude inbound SMS, SMS updates, other messaging channels, and legacy callback formats. Authentication, routing, storage, webhook delivery and retries, failover execution, status transitions, and deciding whether revocation succeeds belong to the mock server, not `vonage_types`.
