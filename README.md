# Zebracat Scoop bucket

Install the [Zebracat CLI](https://github.com/zebracatai/zebracat-cli) on Windows with [Scoop](https://scoop.sh):

```powershell
scoop bucket add zebracat https://github.com/zebracatai/scoop-bucket
scoop install zebracat
zebracat login
```

Update with `scoop update zebracat`.

`bucket/zebracat.json` is written by the CLI's release workflow from each release's
`checksums.txt`. Do not edit it by hand.
