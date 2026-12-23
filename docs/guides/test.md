# Test

Prove a change without an Apple account. Some specs call the package against a pretend App Store, others install the package as npm would publish it.

```sh
make test
```

It builds, then runs the specs your change reaches. If nothing changed since they last passed, it runs none.

## The behaviour specs

They live in `specs/integration/`, and call the package through `src/index.ts`, the file apps import.

| Spec                                        | Proves                                                                              |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `apple-app-store/create.spec.ts`            | The event and its English text, each word translated, and Apple's refusal passed on |
| `apple-app-store/images.spec.ts`            | Both images from download to confirmation, and what happens when one fails          |
| `apple-app-store/list.spec.ts`              | The status each Apple state becomes, an unknown one included                        |
| `apple-app-store/update.spec.ts`            | Only the fields you gave are sent                                                   |
| `apple-app-store/delete.spec.ts`            | The deletion, and an event Apple does not know                                      |
| `apple-app-store/unexpected-answer.spec.ts` | An answer without an id or a state is refused, and says what is missing             |
| `apple-authentication/token.spec.ts`        | The token's signature, content and 20 minutes, and a bad key refused                |
| `send-broadcast/fan-out.spec.ts`            | One result per channel, in order, and a failure that stays alone                    |

## The pretend App Store

`specs/integration/__setup__/stubs/` holds one small file per request Apple may receive, and `app-store.stubs.ts` combines them into situations: an app that accepts the event, one that refuses it, an image that is missing.

- **A request nobody described fails the spec.** So does a described request that never comes.
- **A description is the assertion.** One that names `badge: 'NEW_SEASON'` matches no other badge.
- **It cannot say a field is absent.** For the created event and the update, the stub sends back what it received, and the spec compares it whole.

The key that signs the tokens is a real one, made for each run. It opens nothing.

## The package specs

They live in `specs/cli/node/`. Each installs the tarball npm would publish into a small project, with only its declared dependencies. A file missing from the tarball fails here, as it would for a user.

| Spec                   | Proves                                                               |
| ---------------------- | -------------------------------------------------------------------- |
| `subpaths.spec.ts`     | ESM and CommonJS expose the same names                               |
| `declarations.spec.ts` | A channel and an announcement compile, and an unknown badge does not |

These read `dist/`, not `src/`. If you run one yourself after an edit, run `make build` first, or you test the previous version.

## What no spec proves

- **That Apple still answers this way.** The stubs say what Apple answers, and nothing compares them with the real service. Create a draft event by hand after a change to these calls.
- **That the built file behaves like the source.** The behaviour specs call `src/`, because a separate process would call the real Apple. The package specs only check names and types.

## Would a test notice?

`make mutation` answers that. Stryker breaks the lines you changed, one at a time, and runs the specs. If a broken line passes every spec that runs it, the check fails: that line could break tomorrow in silence.

| To measure     | Run                                                                 |
| -------------- | ------------------------------------------------------------------- |
| Your change    | `make mutation`. It takes the last commit if nothing is uncommitted |
| A whole branch | `npx typescript mutation --since <commit>`                          |
| Every source   | The command below                                                   |

```sh
npx typescript mutation --mutate "$(ls src/*.ts src/*/*.ts src/*/*/*.ts | sed 's/$/:1-500/' | paste -sd, -)"
```

## What earns a test

A behaviour an app relies on gets a spec here. A test of one module is kept only for a pure algorithm with many edge cases, or a failure no real call can cause honestly. No module here has either, so there is no module test today.

## Next

- [Apple App Store](../reference/apple-app-store.md) explains each request the stubs describe.
- [Release](release.md) shows how a proven change reaches npm.
