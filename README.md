# cleanwin-bucket

Scoop bucket for [cleanwin](https://github.com/imajinyun/cleanwin) — AI-friendly Windows cleanup CLI.

## Install

```powershell
scoop bucket add cleanwin https://github.com/imajinyun/cleanwin-bucket
scoop install cleanwin
```

## Usage

```powershell
# check health
cleanwin --json doctor

# preview what can be cleaned
cleanwin --json inspect --categories temp,dev-cache,browser-cache --max-items 20

# create a cleanup plan
cleanwin --json plan --categories temp,dev-cache --older-than-days 7 --output cleanwin-plan.json

# validate and review before execution
cleanwin --json validate-plan --plan-file cleanwin-plan.json
cleanwin --json review-plan --plan-file cleanwin-plan.json
```

## Upgrade / Uninstall

```powershell
scoop update cleanwin
scoop uninstall cleanwin
```

## Notes

- Download URLs include mainland China mirrors (`ghproxy.net`, `mirror.ghproxy.com`) with GitHub as fallback.
- The bucket is updated automatically on every cleanwin release via `repository_dispatch`.
