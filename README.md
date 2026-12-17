# diffing-example

## what is a diff?

A **diff** compares two versions of a file and shows what changed. Lines that
were taken out are shown in red. Lines that were added are shown in green.
Lines that stayed the same are left alone.

When a line is edited, the diff shows the old line in red and the new line in
green. For example, if the limit for lead in drinking water is lowered from 15
to 10, the diff looks like this:

```diff
-lead,total,ug/L,MUN,action level,maximum,15,90th percentile,example drinking water standard
+lead,total,ug/L,MUN,action level,maximum,10,90th percentile,example drinking water standard
```

## why diff lookup tables?

We use lookup tables to check water quality data. For example, a table might
list the highest safe amount of each pollutant in water. If a number in the
table changes, the results of our checks can change too.

Diffing lets us see exactly what changed in a table, so nothing changes by
surprise. I will be diffing to track changes to our lookup tables.

## the example

[`water-quality-thresholds.csv`](water-quality-thresholds.csv) is a sample
lookup table of water quality limits. The numbers are only examples. The pull
request in this repository makes a few changes to the table so you can see
what a diff looks like.
