Algorithm for fast manipulation

sub-setting and matching
Bstring -> Big String

String -> Single sequence
StringX -> Set of sequences

```
# Check the alphabet of the zikaVirus

alphabet(zikaVirus)

  

# Check the alphabetFrequency of the zikaVirus

alphabetFrequency(zikaVirus)

  

# Check alphabet of the zikaVirus using baseOnly = TRUE

alphabet(zikaVirus, baseOnly = TRUE)


# Unlist the set, select the first 21 letters, and assign to dna_seq

dna_seq <- subseq(unlist(zikaVirus), end = 21)

dna_seq

  

# Transcribe dna_seq into an RNAString object and print it

rna_seq <- RNAString(dna_seq)

rna_seq

# Unlist the set, select the first 21 letters, and assign to dna_seq

dna_seq <- subseq(unlist(zikaVirus), end = 21)

dna_seq

  

# Transcribe and translate dna_seq into an AAString object and print it

aa_seq <- translate(dna_seq)

aa_seq
```

### Pattern matching
```
matchPattern(pattern, subject)

vmatchPattern()

findPalindrome()
```