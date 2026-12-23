# Announce on the App Store

Create an [In-App Event](https://developer.apple.com/app-store/in-app-events/) from code. You end with a draft event in App Store Connect, ready for you to review.

## Before you start

You need an app in App Store Connect, and an account allowed to create API keys.

## Get your credentials

1. In App Store Connect, open **Users and Access**, then **Integrations**, then **App Store Connect API**.
2. Choose **Generate API Key**, with **Admin** access. In-App Events require it.
3. Download the `.p8` file. Apple lets you download it once, so store it as a secret right away and never commit it.
4. Note the **Key ID** beside the key, and the **Issuer ID** at the top of the page.
5. Open **Apps**, your app, then **App Information**. The **Apple ID** there is your `appId`.

## Create the event

```ts
import { AppleAppStoreAdapter } from '@jterrazz/broadcast';
import { readFileSync } from 'node:fs';

const apple = new AppleAppStoreAdapter({
    issuerId: '57246542-96fe-1a63-e053-0824d011072a',
    keyId: '2X9R4HXF34',
    privateKey: readFileSync('./AuthKey_2X9R4HXF34.p8', 'utf-8'),
    appId: '6444444444',
});

const event = await apple.create({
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
    cardImageUrl: 'https://cdn.example/season-2-wide.png',
    detailImageUrl: 'https://cdn.example/season-2-tall.png',
});
```

`event.status` is `created`, and `event.id` is Apple's id. Keep the id: you need it to change or delete the event.

> [!IMPORTANT]
> Name your `territories`. Without them, the event is scheduled for the United States alone.

The package stops at the draft. Submit it for review in App Store Connect.

## Change it, follow it, delete it

```ts
await apple.update(event.id, { priority: 'normal' });

const events = await apple.list();

await apple.delete(event.id);
```

`update` can change `deepLink`, `priority`, `requiresPurchase` and `audience`. It ignores the rest without an error: change a title or a date in App Store Connect. `list` gives each event's status, such as `submitted` or `approved`.

## If it goes wrong

| You see                                   | It means                                          | Do this                                                  |
| ----------------------------------------- | ------------------------------------------------- | -------------------------------------------------------- |
| `"pkcs8" must be PKCS#8 formatted string` | `privateKey` is not the content of the `.p8` file | Pass the text of the file, with its first and last lines |
| `App Store Connect API error: 422 ...`    | Apple refused a value                             | Read `responseBody` on the error: Apple names the field  |
| `Failed to download image from ...`       | The image could not be fetched                    | See the note below                                       |
| `Failed to upload image chunk: ...`       | Apple's upload address refused the image          | See the note below                                       |

An image is sent after the event exists. When it fails, the event is already in App Store Connect without it. Find it with `list()` and delete it before you run the script again, or you get two.

## Next

- [Apple App Store](../reference/apple-app-store.md) lists every field, status and limit.
- [Write a channel](write-a-channel.md) sends the same announcement somewhere else too.
