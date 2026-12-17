# diffing-example

A small demonstration of how *diffing* is used to track changes to lookup
tables, using an example table of water quality thresholds.

## what is a diff?

A **diff** is a line-by-line comparison of two versions of a file. It shows
exactly what changed between them, and nothing else:

- lines that were **removed** are marked with `-` (shown in red on GitHub)
- lines that were **added** are marked with `+` (shown in green on GitHub)
- lines that didn't change are shown, unmarked, as context around the changes

A modified line appears as a removal of the old line followed by an addition
of the new one. For example, if the lead threshold is lowered from 15 to 10
ug/L, the diff looks like this:

```diff
-lead,total,ug/L,MUN,action level,maximum,15,90th percentile,example drinking water standard
+lead,total,ug/L,MUN,action level,maximum,10,90th percentile,example drinking water standard
```

Because diffs work on plain text, they are well suited to CSV files: each row
of the table is one line, so a diff shows which rows were added, removed, or
edited.

## why diff lookup tables?

Lookup tables, such as the water quality thresholds in
[`water-quality-thresholds.csv`](water-quality-thresholds.csv), drive the
assessment of data: a sample is compared to the threshold for its analyte,
beneficial use, and so on. When a threshold changes, assessment results
change with it, so it matters to know:

- **what** changed (which rows and which values)
- **when** it changed
- **who** changed it and **why**

I will be keeping lookup tables under version control with git and diffing
them to track these changes. Every edit to a table is recorded as a commit,
and the diff of each commit is a precise, reviewable record of the change.
Old versions are never lost, and any past state of a table can be recovered.

## how changes are reviewed

Changes are made on a separate branch and proposed through a **pull request**
(PR) on GitHub. The PR's "Files changed" tab shows the diff, so reviewers can
see every edited value before the change is merged into `main`.

This repository includes an example: the `dev` branch modifies the thresholds
table, and the pull request from `dev` into `main` shows the resulting diff.

## diffing locally

The same diffs can be viewed from the command line:

```sh
# changes not yet committed
git diff

# changes between two branches
git diff main dev

# history of a single file, with the diff of each commit
git log -p water-quality-thresholds.csv

# highlight changed values within a line, rather than whole lines
git diff --word-diff main dev
```

## note on the data

The values in `water-quality-thresholds.csv` are illustrative only. They
resemble common drinking water and basin plan thresholds but are not an
authoritative source and should not be used for regulatory assessment.
