
Genome elements
- DNA elements
- A set of chromosomes
- Genes
1. Coding and non-coding
2. Proteins responsible for functions
- DNA-to-RNA (transcription)
- RNA-to-protein (translation)

yeast: nam men

```
library(BSgenome.Scerevisiae.UCSC.sacCer3)

# Other available genomes
available.genomes()

#the number of chromosomes
length(yeast)

#names of chromosomes
names(yeast)

#length of chromosomes by DNA base pairs
seqlengths(yeast)

# Select entire sequence
getSeq(yeast)

getSeq(yeast, "chrM")


getSeq(yeast, end = 10)

getSeq(yeastGenome,names = "chrM", end = 30)
```