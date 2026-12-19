# Cirreum.Messaging 3.0.0-preview.1 — a contract that says what it does

The first preview of Cirreum.Messaging 3.0.0, the package's move to .NET 11.

## What's in this preview

**Targets `net11.0`.** `net10.0` applications stay on 2.x, which continues to be serviced.

**Receiving or peeking a single message can return `null`, and the type says so.** The compiler warns where the check is
missing.

**A received message has its `Subject`.** It was only in the provider properties.

**`DeferMessageAsync` is gone.** Only Azure Service Bus defers messages, and the contract had no way to get one back. The
migration guide shows how to do both with the Azure client.

**Null content is rejected** when an `OutboundMessage` is created.

## Compatibility

Breaking: see [MIGRATION-v3.md](MIGRATION-v3.md). This is a prerelease; the 3.0.0 surface may still change
before GA.

## See also

- [MIGRATION-v3.md](MIGRATION-v3.md)
- [CHANGELOG.md](CHANGELOG.md) — `[Unreleased]` collects every 3.0.0 change across the previews.
