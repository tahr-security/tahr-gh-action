# Tahr Github Action

Trigger a Tahr CI/CD assessment from a Github Actions workflow.

This action queues an assessment through the Tahr application CI/CD trigger endpoint and returns the queued assessment id. It does not wait for the scan to finish.

## Usage

```yaml
- name: Tahr Assessment Trigger
  uses: tahr-security/tahr-gh-action@v1
```

```yaml
name: Deploy and scan

on:
  push:
    branches:
      - main

jobs:
  deploy-and-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Your app deployment
        run: ./deploy_my_app.sh

      - name: Trigger Tahr assessment
        id: tahr
        uses: tahr-security/tahr-gh-action@v1
        with:
          application-id: ${{ vars.TAHR_APPLICATION_ID }}
          trigger-token: ${{ secrets.TAHR_TRIGGER_TOKEN }}
          assessment-type: source_code_analysis

      - name: Print assessment id
        run: echo "Queued Tahr assessment ${{ steps.tahr.outputs.assessment-id }}"
```

## Inputs

| Name              | Required | Default                    | Description                                                                                        |
| ----------------- | -------- | -------------------------- | -------------------------------------------------------------------------------------------------- |
| `api-url`         | No       | `https://run.app.tahr.one` | Tahr Convex run host.                                                                              |
| `application-id`  | Yes      |                            | Tahr application id.                                                                               |
| `trigger-token`   | Yes      |                            | CI/CD trigger token generated in Tahr application settings. Store this as a Github Actions secret. |
| `assessment-type` | No       | `source_code_analysis`     | Assessment type key enabled for CI/CD in Tahr.                                                     |
| `reserved-ip-id`  | No       |                            | Optional reserved scanner IP id.                                                                   |
| `testing-instruction-id` | No |                           | Optional testing instruction ID, or `none`. Leave empty to use the application's default.          |
| `context`         | No       |                            | Optional context, up to 4,000 characters, appended to the testing instructions used for the run.   |

## Testing instructions

By default, the assessment uses the application's default testing instructions. Set `testing-instruction-id` to use others:

| Value | Testing instructions used |
| ----- | ------------------------- |
| Left out or empty | The application's default, if there is one |
| `none` | No saved testing instructions |
| An ID | That saved set |

Copy an ID from the application's **Testing instructions** list in Tahr.

```yaml
- name: Trigger Tahr assessment
  uses: tahr-security/tahr-gh-action@v1
  with:
    application-id: ${{ vars.TAHR_APPLICATION_ID }}
    trigger-token: ${{ secrets.TAHR_TRIGGER_TOKEN }}
    assessment-type: full
    testing-instruction-id: none
```

If the ID does not exist or belongs to another application, the action fails with `HTTP 404: Testing instruction not found` and no assessment is queued.

## Pipeline context

Use `context` to tell Tahr what changed in this release and where to focus. Tahr appends it to the testing instructions used for the run under a **Pipeline context** heading; it does not replace them.

```yaml
- name: Trigger Tahr assessment
  uses: tahr-security/tahr-gh-action@v1
  with:
    application-id: ${{ vars.TAHR_APPLICATION_ID }}
    trigger-token: ${{ secrets.TAHR_TRIGGER_TOKEN }}
    assessment-type: full
    context: |
      Release ${{ github.ref_name }}. Checkout and coupon API changed; focus there.
```

Context is checked by Tahr context guardrails. If they reject it, the action fails with `HTTP 422: This context is not accepted or approved.` and no assessment is queued. A rejected trigger still uses the one-minute trigger cooldown.

Build context from text you control or trusted values such as `github.ref_name`. Do not pass pull request titles, pull request bodies, or commit messages: anyone who can open a pull request can write them.

## Allowed assessment types

These default keys can be used when they are published and allowed for CI/CD in Tahr:

- `full`
- `full-no-authz`
- `authorization_only`
- `api-test`
- `client-side`
- `recon`
- `source_code_analysis`

## Outputs

| Name              | Description                                       |
| ----------------- | ------------------------------------------------- |
| `assessment-id`   | Tahr assessment id queued by the trigger.         |
| `assessment-type` | Assessment type accepted by Tahr.                 |
| `status`          | Queue status returned by Tahr, normally `queued`. |

## Tahr setup

1. Open the target application in Tahr.
2. Open the CI/CD tab.
3. Generate a trigger token.
4. Add the token to Github as `TAHR_TRIGGER_TOKEN`.
5. Add `TAHR_APPLICATION_ID` as a repository or organization variable.
6. Make sure the selected assessment type is published and allowed for CI/CD in Tahr.

If an assessment type is not allowed for CI/CD, the action fails with `Unsupported assessment type`.

The CI/CD trigger endpoint is served from `https://run.app.tahr.one`. Using `https://api.tahr.one` for this action returns HTTP 404.

## Security notes

Do not expose the trigger token in workflows that run untrusted pull request code. Prefer running this action after deployment from protected branches.

Pass context only through the `context` input. Do not interpolate `${{ github.event.* }}` values into `run:` scripts.
