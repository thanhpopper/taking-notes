Run length encoding
Rle is S4 container => save long, repetitive vectors

```
Rle(some_numbers)
```

IRanges with logical vector
```
IRanges(c(FALSE, TRUE,..))
```

IRanges are hierarchical data structures can contain metadata. 
```
IRlog1 <- IRanges(start = Rle(c(F, T, T, T, F, T, T, T)))

$IRlog1 
IRanges object with 2 ranges and 0 metadata columns: 
start end width 
<integer> <integer> <integer> 
[1] 2 4 3 
[2] 6 8 3
```

Check lengths() and width()


## Genomic Ranges

```
library(GenomicRanges)
(myGR <- GRanges("chr1:200-300))
```

GRanges attach to each chromosome and each strand.
GRAnges saves metadata in a dataframe or tibble

Check accessors
```
methods(class = "GRanges")

seqnames(gr) # chromosome names

# return an IRanges object for ranges
ranges(gr)

# store metadata columns
mcols(gr)

# generic function to store sequence information
seqinfo(gr)
```

Accessors are both setters and getters function.
can be inherited

[[ABCD1]] is located at chromosome X long arm
-> encodes a protein relevant for the well functioning of brain and lung,
chrX ~ 156 mi bp

```
# Load GenomicRanges package

library(GenomicRanges)

  

# Print seq_intervals

print(seq_intervals)

  

# Create myGR

myGR <- as(seq_intervals, "GRanges")

  

# Extract all the genes in chromosome X as hg_chrXg, then print it

hg_chrXg <- genes(hg, filter = list(tx_chrom = c("chrX")))

hg_chrXg
```

## Manipulating collections of GRanges

GRangesList storing a collections of GRanges

GenomicFeatures use transcript database (TxDB) store metadata, manage genomic locations and relationships between features and identifiers

# A sequence window

To temporarily partition sections of your sequences, you will use the concept of windows of given widths that can move in steps. As you have seen in the video, `GRanges` provides the `slidingWindows()` function, with arguments such as `width` and `step`.

```
slidingWindows(x, width, step = 1L)
```

# Store the overlapping range in rangefound

rangefound <- subsetByOverlaps(hg_chrX, ABCD1)

  

# Print names of rangefound

names(rangefound)

# Prefilter chromosome X "chrX" using seqlevels()

seqlevels(hg) <- c("chrX")

  

# Get all transcripts by gene and print it

hg_chrXt <- transcriptsBy(hg, by = "gene")

hg_chrXt

  

# Select gene `215` from the hg_chrXt

hg_chrXt$`215`