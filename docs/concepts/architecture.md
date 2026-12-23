# One announcement, many channels

You describe the news in plain words, and each channel translates it for its own platform. Knowing where that translation happens tells you what one failure can touch, and what a new channel needs.

## One announcement, from start to end

A game announces its second season on the App Store and on Slack:

1. **You call `sendBroadcast`** with the announcement and the two channels.
2. **Both start at the same time.** Each receives the same announcement: `badge: 'new-season'`, `audience: 'all'`.
3. **The Apple channel translates**: the badge becomes `NEW_SEASON`, the audience becomes `APPROPRIATE_FOR_ALL_USERS`. It creates the event, its English text, then its images.
4. **Slack is down.** Its error is caught and becomes a result, `failed`, with the error in `raw`.
5. **You get two results**, in the order you gave the channels: `created`, then `failed`.

```text
your announcement
      │
      ▼
sendBroadcast
      ├──▶ Apple ──▶ created
      └──▶ Slack ──▶ failed + why
```

`sendBroadcast` never rejects because a channel did, so you always know what happened on each one. It does not retry and does not undo: both depend on the channel.

## Three parts, one direction

| Part         | Where                         | What it knows                                     |
| ------------ | ----------------------------- | ------------------------------------------------- |
| The port     | `src/ports/broadcast.port.ts` | What an announcement is, and what a channel does  |
| The core     | `src/send-broadcast.ts`       | How to call every channel and collect answers     |
| The adapters | `src/adapters/`               | One platform each: its words, its API, its errors |

The core and the adapters depend on the port, never the reverse. No Apple word appears in the port, so adding a platform does not change what you write.

## What a channel promises

A channel has a `name` and four functions: `create`, `update`, `delete` and `list`. All but `delete` answer with results of the same shape:

| Field      | What it holds                                                             |
| ---------- | ------------------------------------------------------------------------- |
| `id`       | The id the platform gave. Empty when `sendBroadcast` reports a failure    |
| `provider` | The channel's name                                                        |
| `status`   | `created`, `submitted`, `approved`, `published`, `rejected` or `failed`   |
| `raw`      | The platform's own answer, or the error, for when you need to look closer |

Only `sendBroadcast` turns an error into a result. If you call a channel yourself, a refusal is thrown at you.

## Inside the Apple channel

`src/adapters/apple/` gives each concern its file, so a change in Apple's vocabulary touches one:

| File                         | Its job                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| `apple-app-store.adapter.ts` | The order of the calls                                                                       |
| `apple-authentication.ts`    | The signed token Apple asks for on each call                                                 |
| `app-store-connect.ts`       | One API call, and its refusal                                                                |
| `apple-app-store.mapping.ts` | Your words into Apple's, and Apple's states into statuses                                    |
| `apple-app-store.schemas.ts` | The shape of Apple's answers. A wrong one is refused at once, before a missing id travels on |
| `apple-event-image.ts`       | An image: downloaded, reserved, uploaded, confirmed                                          |
| `apple-app-store.error.ts`   | `AppleAppStoreError`, with Apple's status and message                                        |

## What you can import

Everything public comes from `@jterrazz/broadcast`, built from `src/index.ts` as ESM and CommonJS: `sendBroadcast`, `AppleAppStoreAdapter`, `AppleAppStoreError`, `createAppleJwt`, and the types. No deeper path can be imported, so the other files are free to move.

## Next

- [Write a channel](../guides/write-a-channel.md) turns this page into a class of your own.
- [Apple App Store](../reference/apple-app-store.md) lists each request and each translated word.
