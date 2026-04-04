```
install.package("BiocManager")

BiocManager.install("")

sessionInfo()
```

[[S4 Object]] vs [[S3]]
S3: 
- CRAN
- Generic function
- Flexible and interactive
- Func depends on first argument
- Bad at evaluating types and naming conventions
- inheriting works, but depends on the input

S4:
- Define classes
- reusability
- validation of types
- naming conventions
- Complex structure

```
isS4()
str()
```

name
slots
contains (inheritance definition)

methods, acessors

```
.S4methods(class = )
show(object)
showClass()

# Investigate the a_genome using show()

show(a_genome)

  

# Investigate some other accesors

organism(___)

provider(___)

seqinfo(___)
```

