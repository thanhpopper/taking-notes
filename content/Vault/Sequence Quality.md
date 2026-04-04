Quality scores to register error prob

Encoding - Phred+ 33

```
quality()

sread(fqsample)

```

# Exploring sequence quality

It is your turn to perform a quality control check on the `fqsample`. This is an important step before starting further analyses to quickly identify data problems.

To check the encoding values for each letter in `quality()`, use `encoding()`:

```
encoding(quality(fqsample))
```

For a quality assessment (QA) summary use `qa()`:

```
qaSummary <- qa(fqsample, type = "fastq", lane = 1)
```

This `qaSummary` has already been created for you. QA elements can be accessed with `qaSummary[["nameElement"]]`, where `nameElement` is the name of the element you wish to inspect.

Now it's time to take a closer look at the frequency of nucleotides per cycle. The best way to do this is by making a visualization. Usually, the first cycles are a bit random, and then the frequency of nucleotides should stabilize with the coming cycles.

This exercise uses the complete `fastq` file [SRR1971253](https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR1971253) with some pre-processing done for you:

```
library(ShortRead)
fqsample <- readFastq(dirPath = "data", 
                      pattern = "SRR1971253.fastq")
# extract reads                      
abc <- alphabetByCycle(sread(fqsample))

# Transpose nucleotides A, C, G, T per column
nucByCycle <- t(abc[1:4,]) 

# Tidy dataset
nucByCycle <- nucByCycle %>% 
  as_tibble() %>% # convert to tibble
  mutate(cycle = 1:50) # add cycle numbers
```

Your task is to make a Nucleotide Frequency by Cycle plot using `tidyverse` functions!

```
nucByCycle %>%

# Gather the nucleotide letters in alphabet and get a new count column
pivot_longer(-cycle, names_to = "alphabet", values_to = "count") %>%

ggplot(aes(x = cycle, y = count, color = alphabet)) +

geom_line(size = 0.5 ) +

labs(y = "Frequency") +

theme_bw() +

theme(panel.grid.major.x = element_blank())
```