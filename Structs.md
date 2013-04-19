Cilantro provides user interfaces components for interacting with data. This requires being able to fetch, temporarily store, and manipulate many _frames_ of data. Conveniently most data is represented in a record/row based structure with supplementary descriptive metadata such as rows of data with column header labels.

To generalize the terms a bit more focusing on dimensionality, there are three core structures:

## Datum

A single instance/point of data. The contents can be arbitrarily complex, but will be assumed to be self-contained and structure-less.

## Series

1-dimensional array of datums either of the same type of different types.

## Frame

2-dimensional array of series.