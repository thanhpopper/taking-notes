Let's say that you are interested only in those reads that start with the pattern `"ATGCA"`. A tiny filtering function can do the job, making use of the `srFilter()` function:

```
myStartFilter <- srFilter(function(x) substr(sread(x), 1, 5) == "ATGCA")
```

This function, which has been created for you, takes a `ShortRead` derived object as an input and outputs the reads starting with the pattern `"ATGCA"`. 

```
x[func(x)]
```

Awesome! Now that you've had some practice with filtering reads, let's use the function `polynFilter()`. This function selects reads that contain less than a given number of duplicate nucleotides. For example, `polynFilter(threshold = 20, nuc = c("A"))` will select all reads that contain less than 20 A's. The parameter `nuc` is a character vector containing IUPAC symbols for nucleotides or the value `"other"` for all non-nucleotide symbols.