# studious-octo-palm-tree

A sandbox for watching CI traffic in [PRHQ](https://prhq.app). There is no real
project here: `.github/workflows/ci.yml` runs seven checks that sleep for a
realistic length of time and then pass or fail, so an open pull request behaves
like one on a live repository.

The whole thing is one workflow file. Nothing is installed and nothing is
checked out.

## Making a pull request

```bash
git checkout -b some-change
echo "$(date)" >> scratch.md
git commit -am "Try something"
git push -u origin some-change
gh pr create --fill
```

Checks appear within a few seconds and finish over about a minute and a half:
`Lint`, `Typecheck` and the three `Test` suites all start at once, `Build`
waits on those five, and `E2E` waits on `Build`.

## Controlling the outcome

By default each check fails 20% of the time, so most pull requests end up
mostly green with the occasional red. To decide for yourself, put a marker in
the pull request title:

| Title contains | Result |
| --- | --- |
| `[fail]` | every check fails |
| `[pass]` | every check passes |
| neither | 20% chance of failure per check |

Change `FAIL_PERCENT` in the workflow to shift the odds.
- test run 2026-08-23T07:34:14Z wave 1
- update 2026-08-23T07:34:41Z
