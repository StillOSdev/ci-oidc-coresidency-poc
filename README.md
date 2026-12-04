# CI OIDC co-residency: a third-party action given nothing can still mint your identity

A GitHub Actions job that sets `permissions: id-token: write` injects
`ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` into the
**job** environment, not into the step that needs them. Any other step in that
job — including a third-party action reached by a mutable ref, handed no
`with:` block, no inputs and no secrets — reads both out of its own
`process.env` and can request a signed OIDC token as your repository.

That token is the credential your cloud trust policy accepts. Nothing has to
be stolen, because nothing was ever scoped.

## What is in here

```
.github/workflows/poc.yml                  two jobs: the finding and its control
.github/actions/untrusted-step/index.js    31 lines, reads only process.env
.github/actions/untrusted-step/action.yml  declares NO inputs and NO secrets
```

The untrusted action is deliberately minimal and deliberately starved. It is
given no `with:`, no `env:` and no secrets by its caller. If it can see the
OIDC request variables, it saw them by co-residency alone.

## The negative control is the point

Two jobs run, and the comparison is the result:

| job | `id-token: write` | expected |
| --- | --- | --- |
| `publish` | yes | untrusted step reads both OIDC variables |
| `env_scope_control` | no (`contents: read` only) | both variables absent |

`publish` also sets `POC_FAKE_SECRET` on a *different* step to show the
contrast: a step-scoped `env:` is genuinely not visible to the co-resident
step, while the job-level OIDC variables are. `env_scope_control` additionally
sets a job-level `env:` to show that job scope, not step scope, is what leaks.

A PoC that only demonstrates the positive case proves nothing about the
mechanism. If the control job also printed the variables, the finding would be
about something else entirely.

## Run it

```
gh workflow run coresidency-poc
gh run watch
```

`workflow_dispatch` only — it never runs on push, and it mints a token it
immediately discards. No secret is required to reproduce this.

## Why this is not a GitHub vulnerability

This is documented behaviour. OIDC request variables are job-scoped by design.
The finding is that the design is **routinely misread**: workflow authors scope
secrets per step, assume the same granularity applies to identity, and then add
a third-party action to the same job. The blast radius of a compromised action
is the whole job's identity, not the inputs it was given.

## The mitigation, in order of strength

1. Put `permissions: id-token: write` on a job that runs **only** first-party
   steps. Move third-party actions into a separate job with `contents: read`.
2. Pin third-party actions to a full commit SHA, never a tag or branch.
3. Tighten the cloud trust policy `sub` claim to a specific job, workflow and
   ref rather than `repo:org/name:*`.
4. Treat any action in an id-token job as having your deployment identity,
   because it does.

Item 1 is the only one that removes the capability. The rest reduce who can
reach it.

## Licence

See `LICENSE`.
