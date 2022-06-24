## Sum of Pairs Error

Subcommand: `sp`

```
USAGE:
    ogcat sp [OPTIONS] --ref <REFERENCE> --est <ESTIMATED>

OPTIONS:
    -e, --est <ESTIMATED>           Path to estimated alignment in FASTA format
    -h, --help                      Print help information
        --ignore-case               Treats lower-case letters NOT as insertion columns for both
                                    reference and estimated
        --ignore-case-est           "ignore-case" only for the estimated alignment
        --ignore-case-ref           "ignore-case" only for the reference alignment
    -m, --missing <MISSING_CHAR>    Specifies an additional character denoting missing data (gap)
    -r, --ref <REFERENCE>           Path to reference alignment in FASTA format
        --restricted                Allows comparison when the reference is a subset of the
                                    estimated
```

The default behavior mimics `FastSP.jar` when run with `-ml -mlr`, that is, lower case letters are treated as singleton insertions.

The JSON output format (using `ogcat --format json sp [...]`) looks something like this:

```json
{
  "shared_homologies": 430069224,
  "ref_homologies": 497454187,
  "est_homologies": 494114054,
  "ref_columns": 4068,
  "est_columns": 3223,
  "spfp": 0.12961547942532312,
  "spfn": 0.13545963580360817,
  "expansion": 0.7922812192723697
}
```

where the column count takes into account lower-case letters (i.e., singleton columns), and the expansion
score is defined as `est_columns/ref_columns`.

## Masking

Mask by missing data (gap / `X` for AA, `N` for NT)

```shell
ogcat mask -p $ratio $src $masked
```

where `$ratio` ranges in `[0, 1]`, for example `0.99` means 99% gappy (or missing data) columns are removed.