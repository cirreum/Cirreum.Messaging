# Cirreum.Messaging v2 → v3 Migration

## Why v3

v3 is the package's move to .NET 11. It also corrects the contract where it did not say what happens, and removes one
operation that only Azure Service Bus has.

## Breaking Changes — Find/Replace Table

| Removed or changed | Replace with |
|---|---|
| `net10.0` | `net11.0`. A `net10.0` application stays on 2.x. |
| `ReceiveMessageAsync` and `PeekMessageAsync` return a message | They return `null` when there is none. Check for it. |
| `DeferMessageAsync` | The broker's own client, see below |
| `ProviderProperties["Subject"]` on a received message | `Subject` |
| `new OutboundMessage` with null content | Pass an empty array or string for an empty message. Null throws. |

## Migration Walkthrough

1. **Target `net11.0`** and use the .NET 11 SDK.
2. **Check for `null`** after receiving or peeking a single message. The compiler warns where the check is missing.
3. **Replace `DeferMessageAsync`.** A deferred message only comes back when it is asked for by its sequence number, which
   the contract never offered. With Azure Service Bus, use its client for both steps:

   ```csharp
   await client.UseClient<ServiceBusClient>(async bus => {
   	await using var receiver = bus.CreateReceiver("orders.pending.v1");

   	var message = await receiver.ReceiveMessageAsync();
   	await receiver.DeferMessageAsync(message);

   	// Keep the number: it is the only way to get the message back.
   	var deferred = await receiver.ReceiveDeferredMessageAsync(message.SequenceNumber);
   	await receiver.CompleteMessageAsync(deferred);
   });
   ```

## For a Messaging Provider

- Return `null` from `ReceiveMessageAsync` and `PeekMessageAsync` when there is no message, not an empty one.
- Implement `Subject` on received and peeked messages: an empty string when the message has none.
- Delete `DeferMessageAsync`.

## What Didn't Change

- Sending, the batch and streaming receives, and the three property bags.
- `Complete`, `Abandon`, `DeadLetter` and `RenewLock`.

## Downstream Package Impact

`Cirreum.Messaging.Azure` makes the provider changes above with its own major. `Cirreum.Runtime.Messaging` only moves to
`net11.0`.
