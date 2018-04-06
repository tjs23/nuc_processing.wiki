# NCC data format

The main NCC output format for contact data takes the form of whitespace-separate
lines, where each line represents a different chromosomal contact that pairs two
chromosomal regions. This format specifies more than just the chromosome contact
map: it also records the original read locations within the (ligated) primary RE
digest fragments, strand information, ambiguity information and information to
relate the data back to the original FASTQ input files. Accordingly this format
can be used for data filtering and validation.

The columns of NCC files correspond to: 

*   Name of chromosome A
*   First base position of sequence read A
*   Last base position of sequence read A
*   5' base position of primary RE fragment containing read A
*   3' base position of primary RE fragment containing read A
*   The strand of sequence read A
*   Name of chromosome B
*   First base position of sequence read B
*   Last base position of sequence read B
*   5' base position of primary RE fragment containing read B
*   3' base position of primary RE fragment containing read B
*   The strand of sequence read B
*   The number of the ambiguity group to which the paired reads belong
*   The ID number of the read pair in the original FASTQ files
*   Whether read pairs are swapped relative to original FASTQ files

i.e:

`chr_a start_a end_a re1_a_start re1_a_end strand_a chr_b start_b end_b re1_b_start re1_b_end strand_b ambig_group pair_id swap_pair`

For example two lines could be:

> `chr10 100002828 100002899 100002733 100003107 + chr10 100015771 100015700 100015676 100016001 - 1498612 1534464 0`
> `chr10 100007729 100007658 100007551 100008354 - chr13 107185630 107185700 107184984 107185698 + 1009602 1032357 1`

