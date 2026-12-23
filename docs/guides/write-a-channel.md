# Write a channel

Send your announcements somewhere new, such as Slack, email or your own site. A channel is one class with a name and four functions, and it can live in your app.

## Write the class

This one posts to a Slack webhook. A webhook only accepts new messages, so the other functions say so:

```ts
import type { Broadcast, BroadcastProviderPort, BroadcastResult } from '@jterrazz/broadcast';

export class SlackChannel implements BroadcastProviderPort {
    readonly name = 'slack';
    private readonly webhookUrl: string;

    constructor(webhookUrl: string) {
        this.webhookUrl = webhookUrl;
    }

    async create(broadcast: Broadcast): Promise<BroadcastResult> {
        const response = await fetch(this.webhookUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ text: `*${broadcast.title}*\n${broadcast.longDescription}` }),
        });
        if (!response.ok) {
            throw new Error(`Slack answered ${response.status}`);
        }
        return { id: broadcast.title, provider: this.name, status: 'published' };
    }

    async update(): Promise<BroadcastResult> {
        throw new Error('A webhook message cannot be changed');
    }

    async delete(): Promise<void> {
        throw new Error('A webhook message cannot be deleted');
    }

    async list(): Promise<BroadcastResult[]> {
        return [];
    }
}
```

## Use it

```ts
const results = await sendBroadcast(announcement, [apple, new SlackChannel(webhookUrl)]);
```

You get two results, Apple's then Slack's. Nothing else has to know your channel exists.

## Throw when it fails

Do not catch your own errors in `create`. `sendBroadcast` turns a throw into a `failed` result, with your error in `raw`, and the other channels carry on. A caught error would look like a success.

Pick the [status](../concepts/architecture.md#what-a-channel-promises) that is true when `create` ends: `published` if people can already see it, `created` if someone must still approve it.

## Ship it in this package

A channel many apps need can live here instead:

| What                 | Where                                                                                           |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| The class            | `src/adapters/<channel>/<channel>.adapter.ts`, exported from `src/index.ts`                     |
| Its errors and login | Their own files in the same folder, as `apple/` does                                            |
| Its proof            | Specs in `specs/integration/<channel>/`, against [a pretend API](test.md#the-pretend-app-store) |
| Its page             | `docs/reference/<channel>.md`                                                                   |

These are planned, and none is started: Google Play promotional events, push notifications (APNs and FCM), email digests, and a JSON endpoint for banners in web and desktop apps.

## Next

- [Architecture](../concepts/architecture.md) shows what happens around your class.
- [Develop](develop.md) sets up this repository, if you ship the channel here.
