# Pre-flight checks
* Do you have the right primers? Try using `head -40000 for.fq | tools/check_primers.pl ACGT` to see if that primer is actually present.
* Do you have the right barcodes? Try using `head -40000 for.fq | tools/count_barcodes.pl` to see the list of barcode reads.
* Is your fastq in the old (Illumina 1.3) format? Check the [quality scores (usearch)](http://www.drive5.com/usearch/manual/quality_score.html). If you have old format, use `tools/convert_fastq.pl for.fq` to move to new quality scores.
* Are your input files too big? usearch will max out at 2 Gb, so maybe you'll want to `tools/split_fastq.pl 1.0 for.fq` to split into 1 Gb chunks.

# Gird up thy input data
* You should have a primers fasta with either one entry `forward` or two entries `forward` and `reverse`. The reverse barcode is in the sense that it will be found in the reverse reads fastq.
* You should have a barcodes fasta/

# Start the pipeline
If you have more than 1 Gb of data, you'll probably have to split it up before starting.

    van.py merge for.fq rev.fq -o merge.fq
    van.py find_primers primers.fa merge.fq -o trim.usr
    van.py trim_primers trim.usr merge.fq -o trim.fq
    van.py demultiplex barcodes.fa trim.fq -o map.fq
    van.py filter map.fq -o filter.fa

If you split, you'll need to concatenate the filtered fasta files before dereplicating.

    van.py derep filter.fa -i prov.json -o derep.fa -m 2
    van.py seq_table prov.json -o seq.counts

# AhoyTU
To call OTUs, you might want to try...