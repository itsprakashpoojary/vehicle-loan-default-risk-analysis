# Data

| File | Description |
|------|-------------|
| `data.xlsx` | Raw vehicle loan dataset: **233,154 records x 41 columns**, no duplicate rows. `Employment.Type` is the only column with missing values (7,661 rows, 3.29%). |
| `Data_Dictionary.xlsx` | Definition of every variable in the dataset. |

A readable version of the dictionary is in [`../docs/data_dictionary.md`](../docs/data_dictionary.md).

> Raw column names such as `Date.of.Birth` or `PERFORM_CNS.SCORE` are converted to `snake_case` (`date_of_birth`, `perform_cns_score`) inside the notebook.

> `data.xlsx` is ~43 MB. GitHub accepts files up to 100 MB, but warns above 50 MB. If you ever grow this file, use [Git LFS](https://git-lfs.com/).
