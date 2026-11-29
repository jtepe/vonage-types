# Who talks to whom in the Messages API?

For SMS and RCS, there are two conversations to keep apart. **The business and the customer exchange messages. The application and the Messages API exchange HTTP requests.** The JSON fields `from` and `to` identify the parties to the message, not the computers exchanging the HTTP request.

## Participants and their identifiers

| Participant or role | How to recognize it |
| --- | --- |
| Business | The organization communicating with the customer. It operates (or delegates) the application and uses a channel-specific sender identity. |
| Business application | The software that calls the API and receives callbacks. Its API application registration identifies it to the service and can associate webhook URLs with it. The application ID is not the sender address. |
| SMS sender / RCS agent | The business’s identity **inside the conversation**. For SMS this may be a phone number or an alphanumeric sender ID where supported. For RCS it is a registered agent with an agent ID. The agent is not an HTTP server, application ID, or webhook URL. |
| Telekom Messages API (Vonage Messages API) | The service that accepts send and update requests, passes messages to the channel, and calls the application’s webhooks. “Telekom” and “Vonage” do not denote two calls the application must make. |
| Channel delivery infrastructure | The SMS carrier network or RCS delivery platform between the service and the customer’s device. The application uses the Messages API rather than calling these systems directly. |
| Customer and handset | The person and device receiving the SMS or RCS message. The customer’s phone number is the outbound `to` and, for an inbound RCS reply, the `from`. |
| Webhook receiver | An HTTP endpoint exposed on behalf of the application, not another party in the conversation. The **status** endpoint receives delivery reports; the **inbound** endpoint receives customer messages. A per-send `webhook_url` overrides the status destination, not the inbound destination. |

## Sending an SMS or RCS message

![Three directions: application to API for the send request, business sender to customer for the message, and API to application for the status webhook.](figures/outbound.svg)

The application submits `POST /v1/messages` with the SMS sender or RCS agent in `from` and the customer’s number in `to`. The API responds `202` with a `message_uuid`: this means **accepted**, not delivered. The API reports subsequent outcomes to the status webhook. Even though that HTTP request travels back to the application, it still describes the **original outbound message**; the sender and recipient do not swap.

## Receiving an RCS reply

![Three directions: customer to business agent for the RCS reply, API to application for the inbound webhook, and application to API for an optional read update.](figures/inbound.svg)

Suppose a customer taps **Confirm** in a conversation with a shop. The reply is a *new* message: `from` is the customer’s number and `to` is the shop’s RCS agent ID. The Messages API posts that payload to the shop’s **inbound webhook URL**. The URL tells the API where to deliver the HTTP request; the agent ID tells the shop which messaging identity the customer addressed.

The application acknowledges the webhook with HTTP `200`. That only acknowledges receipt by the endpoint. To mark the customer’s message as read, the application can separately send `PATCH /v1/messages/{message_uuid}` with `{"status":"read"}`, using the **inbound** UUID. To request revocation of a business message instead, it uses that **outbound** UUID and `{"status":"revoked"}`. Neither update is a webhook.

## In a development test

The mock server stands in for the Messages API: the application sends it the same requests and receives the same callback shapes. A test can simulate customer replies and delivery reports without a handset or carrier. `vonage_types` is not a participant on the network; it supplies the shared payload types described in the [type proposal](proposal.md).

Sources: Telekom [Messages overview](https://docs.developer.telekom.com/en/messages/overview?source=messages) and [Messages API reference](https://docs.developer.telekom.com/en/api/messages).
