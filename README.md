# Reverse Complement Generator

A C program that computes the reverse complement of a DNA sequence.

## Biology background
DNA is double stranded. Given a 5'→3' sequence, the reverse complement
is the opposing strand read in the 5'→3' direction.
Rules: A↔T and G↔C, then reverse the result.

## How to compile
gcc reverse_complement.c -o reverse_complement

## How to run
./reverse_complement

## Example
Input  : ATGCG
Output : CGCAT

## Concepts used
- Functions and return values in C
- Pointers and in-place string modification
- Two-pointer swap algorithm
- toupper() for case-insensitive input

## Author
K Vaishali
MSc Bioinformatics
