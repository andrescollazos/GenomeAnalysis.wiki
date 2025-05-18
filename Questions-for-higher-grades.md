# To get a 4

## Reads quality control

### 1.​ What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?

FASTQ has 4 lines per read: Identifier (ID), sequence, `+` optionally followed by the ID, and ASCII-encoded quality scores. Quality shows per-base confidence: each character encodes a Phred score, which reflects how confident the machine is that a base is correct. Paired reads are in two files (R1 and R2) and matched by their IDs (`/1` and `/2`).



