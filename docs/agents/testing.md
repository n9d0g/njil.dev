# Writing tests

Read this before adding or changing a test.

## Where tests live

- Unit tests sit next to the module they test, as `src/lib/<module>/<module>.test.ts`, and run with `vp run test` (Vitest through Vite+). They import from `vite-plus/test`.
- There are no browser or end-to-end tests. Astro pages and components are checked by `vp run check` (types) and by looking at dev.njil.dev after a deploy.

## The rules

1. **Test a module through its public interface** (`src/lib/<module>/index.ts`), not its helpers. A test that has to reach inside a module is a sign the module's interface is missing something.
2. **Swap the outside world for the module's in-memory adapters.** Modules take their dependencies as arguments (a store, a mailer, a human check), and each has an in-memory adapter in `adapters/memory.ts` (e.g. `createMemoryStore`, `createRecordingMailer`, `createStubHumanCheck`). Tests never call Sanity, Resend, reCAPTCHA, GitHub or Discord, and need no secrets.
3. **Test a rule once,** at the module that owns it. Before adding a test, search for the rule; if a test already covers it, extend that test.
4. **Variations of a rule are one `test.each`,** with one row per distinct branch plus the boundaries.
5. **A real adapter gets a test only for what's its own** (e.g. how `sanity-store.ts` derives Subscriber ids, ADR-0001), never through the network.
6. **A regression test names its issue** (`… (#123)`).

## Proof

A new test earns its place when it fails without its rule. Break the rule once, watch the test fail, then restore it. Say so in the PR.
