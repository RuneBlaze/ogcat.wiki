## Masking

Mask by missing data (gap / `X` for AA, `N` for NT)

```shell
ogcat mask -p $ratio $src $masked
```

where `$ratio` ranges in $[0, 1]$, for example $0.99$ means 99% gappy (or missing data) columns are removed.