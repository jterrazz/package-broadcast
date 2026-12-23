# @jterrazz/broadcast

Write an announcement once and send it to every channel you use. The App Store's
In-App Events are built in, and you can add any other channel in one small class.

## Why it exists

Season 2 of your game opens on Thursday. The App Store wants an event with a
badge, a purpose and a schedule in its own words. Your Slack wants a sentence.
Your site wants a banner. So the same news is written three times, and when the
Slack call fails, nobody is sure whether the App Store got it.

With this package you describe the news once, in plain fields. Each channel
translates it, all are called at the same time, and you get one answer per
channel. One that fails does not stop the others.

## How it works

`sendBroadcast` hands your announcement to each channel and waits for all of
them. A channel is any object that knows how to create, update, delete and list.

```text
one announcement
      │
      ▼
sendBroadcast
      ├──▶ App Store ──▶ created
      ├──▶ Slack ──────▶ failed
      └──▶ your banner ▶ published
      │
      ▼
one result per channel,
in the order you gave
```

## Try it

You need Node.js 24 or later, and no Apple account: this script uses two pretend
channels, one of which breaks.

```sh
npm install @jterrazz/broadcast
```

```js
// try.mjs
import { sendBroadcast } from '@jterrazz/broadcast';

const terminal = {
    name: 'terminal',
    create: async ({ title }) => {
        console.log(`Announcing: ${title}`);
        return { id: 'line-1', provider: 'terminal', status: 'published' };
    },
};
const broken = {
    name: 'broken',
    create: async () => {
        throw new Error('no network');
    },
};

const results = await sendBroadcast({ title: 'Season 2 is live!' }, [terminal, broken]);
for (const { provider, status } of results) {
    console.log(`${provider}: ${status}`);
}
```

`node try.mjs` prints:

```text
Announcing: Season 2 is live!
terminal: published
broken: failed
```

Sending only calls `create`, so the script stops there. A real channel has all four
functions, and TypeScript asks for them.

## Send it to the App Store

```ts
import { AppleAppStoreAdapter, sendBroadcast } from '@jterrazz/broadcast';

const apple = new AppleAppStoreAdapter({
    issuerId: 'your-issuer-id',
    keyId: 'YOUR_KEY_ID',
    privateKey: process.env.APP_STORE_PRIVATE_KEY!,
    appId: '6444444444',
});

await sendBroadcast(
    {
        title: 'Season 2 is live!',
        shortDescription: 'New features and challenges await',
        longDescription: 'Explore new game modes, leaderboards, and exclusive rewards.',
        badge: 'new-season',
        audience: 'all',
        priority: 'high',
        startDate: new Date('2027-04-01'),
        endDate: new Date('2027-04-30'),
        deepLink: 'myapp://seasons/2',
        territories: ['USA', 'FRA'],
    },
    [apple],
);
```

This creates a draft event in App Store Connect.
[Announce on the App Store](docs/guides/announce-on-the-app-store.md) says where
to find the four credentials.

## Find your way

| You want to                       | Read                                                                  |
| --------------------------------- | --------------------------------------------------------------------- |
| Create your first App Store event | [Announce on the App Store](docs/guides/announce-on-the-app-store.md) |
| Add Slack, email or your own site | [Write a channel](docs/guides/write-a-channel.md)                     |
| Understand how it fits together   | [Architecture](docs/concepts/architecture.md)                         |
| Know what Apple receives          | [Apple App Store](docs/reference/apple-app-store.md)                  |
| Change this package               | [Develop](docs/guides/develop.md)                                     |
| See every page                    | [The map](docs/README.md)                                             |

A coding agent can start from the
[`studio-broadcast` skill](skills/studio-broadcast/SKILL.md).

## License

MIT
