### Reference genome 
- GRCh38 Genome Build Version: [GRCh38DH](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/)

| file name | size | md5sum |
|--------------------------------|------------|----------------------------------|
| GRCh38_hla_decoy_ebv.fa        | 3263683042 | 64b32de2fc934679c16e83a2bc072064 |
| GRCh38_hla_decoy_ebv.fa.fai    | 154196     | 5ccc91e56dc4a05448dd5b9507ec6bc6 |
| GRCh38_hla_decoy_ebv.fa.gz     | 918931038  | 9513ce08c458ac88f8411dcf01097a1f |
| GRCh38_hla_decoy_ebv.fa.gz.fai | 154196     | 5ccc91e56dc4a05448dd5b9507ec6bc6 |

The above files need to be staged under a path in the file system where workflow
jobs can access. The files can be downloaded using `wget`, one example is given as
below:

```
wget https://object.cancercollaboratory.org:9080/swift/v1/genomics-public-data/reference-genome/GRCh38_hla_decoy_ebv/GRCh38_hla_decoy_ebv.fa.fai
```

- This reference genome is used by the ICGC ARGO for DNA-Seq Analysis. This file is composed of the following sequences:
  - GRCh38 primary assembly
  - Decoy sequences
  - Epstein-Barr virus (EBV) sequence
  - Alternate loci scaffolds
  - HLA sequences