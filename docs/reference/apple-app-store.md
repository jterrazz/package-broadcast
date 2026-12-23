# Apple App Store

What `AppleAppStoreAdapter` sends to App Store Connect, how it reads the answers, and what Apple limits. The values come from `src/adapters/apple/`. To create a first event, follow [Announce on the App Store](../guides/announce-on-the-app-store.md).

## Options

| Option       | What it holds                                   |
| ------------ | ----------------------------------------------- |
| `issuerId`   | The Issuer ID of your App Store Connect account |
| `keyId`      | The Key ID of the API key                       |
| `privateKey` | The content of the `.p8` file, not its path     |
| `appId`      | The app's Apple ID, such as `6444444444`        |

All four are required. The channel's `name`, in every result, is `apple-app-store`.

## What each call sends

Each call signs a fresh token, valid 20 minutes, the longest Apple accepts.

| Call                | Requests, in order                                                | Answers                               |
| ------------------- | ----------------------------------------------------------------- | ------------------------------------- |
| `create(broadcast)` | `POST /appEvents`, `POST /appEventLocalizations`, then the images | The event's id, with status `created` |
| `list()`            | `GET /apps/{appId}/appEvents`                                     | One result per event                  |
| `update(id, patch)` | `PATCH /appEvents/{id}`                                           | The event's status after the change   |
| `delete(id)`        | `DELETE /appEvents/{id}`                                          | Nothing                               |

- `create` leaves a draft and writes one language, `en-US`.
- `update` sends `deepLink`, `priority`, `requiresPurchase` and `audience`, when you give them. A title, a description, a date, a territory or an image is ignored without an error.
- `raw` holds Apple's answer, or the event itself for `list`.

### Images

For each image URL, `create` downloads the image, reserves a place with `POST /appEventScreenshots`, uploads it in the pieces Apple asks for, then confirms with `PATCH /appEventScreenshots/{id}`.

- The file is named `event-card.jpg` when its host serves it as JPEG, `event-card.png` otherwise. The detail image follows the same rule.
- An empty URL uploads nothing.
- Images come last. If one fails, `create` fails, but the event and its text already exist in App Store Connect.

## How each field translates

| Your field         | Required | What Apple receives                                                                    |
| ------------------ | -------- | -------------------------------------------------------------------------------------- |
| `title`            | Yes      | `referenceName`, and the localized `name`                                              |
| `shortDescription` | Yes      | The localized `shortDescription`                                                       |
| `longDescription`  | Yes      | The localized `longDescription`                                                        |
| `startDate`        | Yes      | `eventStart`, and `publishStart`: the event shows from its first day                   |
| `endDate`          | Yes      | `eventEnd`                                                                             |
| `badge`            | Yes      | `badge`, see below                                                                     |
| `audience`         | Yes      | `purpose`, see below                                                                   |
| `priority`         | Yes      | `priority`: `NORMAL` or `HIGH`                                                         |
| `requiresPurchase` | No       | `purchaseRequirement`: `IN_APP_PURCHASE` when true, else `NO_COST_ASSOCIATED`          |
| `territories`      | No       | The schedule's `territories`, in three letters such as `FRA`. `USA` alone when missing |
| `deepLink`         | No       | `deepLink`, empty when missing                                                         |
| `cardImageUrl`     | No       | The `EVENT_CARD` image, 16:9                                                           |
| `detailImageUrl`   | No       | The `EVENT_DETAILS_PAGE` image, 9:16                                                   |

| Your `badge`    | Apple's         |
| --------------- | --------------- |
| `challenge`     | `CHALLENGE`     |
| `competition`   | `COMPETITION`   |
| `live-event`    | `LIVE_EVENT`    |
| `major-update`  | `MAJOR_UPDATE`  |
| `new-season`    | `NEW_SEASON`    |
| `premiere`      | `PREMIERE`      |
| `special-event` | `SPECIAL_EVENT` |

| Your `audience` | Apple's `purpose`           |
| --------------- | --------------------------- |
| `all`           | `APPROPRIATE_FOR_ALL_USERS` |
| `active-users`  | `APPROPRIATE_FOR_ALL_USERS` |
| `new-users`     | `ATTRACT_NEW_USERS`         |
| `lapsed-users`  | `ATTRACT_LAPSED_USERS`      |

## What a status means

| Apple's event state    | Your `status` |
| ---------------------- | ------------- |
| `DRAFT`                | `created`     |
| `WAITING_FOR_REVIEW`   | `submitted`   |
| `APPROVED`, `ACCEPTED` | `approved`    |
| `PUBLISHED`, `PAST`    | `published`   |
| `REJECTED`             | `rejected`    |
| Any other              | `created`     |

## Errors

| What happened                             | What is thrown                                                                      |
| ----------------------------------------- | ----------------------------------------------------------------------------------- |
| App Store Connect refused a call          | `AppleAppStoreError`, with `statusCode` and Apple's `responseBody`                  |
| Its answer lacks something we read        | `Error`: `App Store Connect answered an unexpected shape:`, then what is missing    |
| An image could not be fetched or uploaded | `Error`: `Failed to download image from ...` or `Failed to upload image chunk: ...` |

The last two can follow a `create` that already made the event.

## Call Apple yourself

`createAppleJwt({ issuerId, keyId, privateKey })` returns the signed token (ES256), for a call this package does not make. Send it as `Authorization: Bearer <token>`.

## Apple's limits

| Limit                                | Value                |
| ------------------------------------ | -------------------- |
| `title`                              | About 30 characters  |
| `shortDescription`                   | About 50 characters  |
| `longDescription`                    | About 120 characters |
| Approved events in App Store Connect | 15 at a time         |
| Events published on the App Store    | 10 at a time         |
| Length of an event                   | 31 days              |
| Promotion before it starts           | 14 days              |

The package checks none of them, so Apple is the one that refuses.
