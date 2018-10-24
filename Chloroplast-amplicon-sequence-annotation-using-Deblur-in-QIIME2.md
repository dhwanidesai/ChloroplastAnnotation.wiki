# Pre-processing to separate overlayed sequence files

We describe the protocol for chloroplast annotation using the current QIIME2 package, where, instead of OTUs, we identify actual denoised Sequence Variants with the Deblur method (https://github.com/biocore/deblur). This protocol is essentially based on the SOP described at the Microbiome Helper Wiki (Comeau et al., 2017) page: https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2

For obvious cost-saving reasons, our sequencing samples are often overlayed, i.e different samples are pooled and simultaneously sequenced in one run with different primer sequences. These primer sequences can later be used to separate the different types of sequences in the same sequencing run. So before we start with QIIME2, we have to do a bit of pre-processing to separate the reads into demultiplexed files.

Starting with raw fastq files which could have other types of sequences e.g nifH overlayed in the files, we need to separate the 16S sequences by using the forward and reverse 16S primer sequences.

We can do this using the Perl script separate-sequences-by-primers.pl 
We need to run this script separately on the Forward and Reverse fastq sequence files specifying the forward and 
reverse primer sequences respectively

Note:- Make sure that the output folders or storing the 16S and not-16S (those that do not match the primer sequence) already exist and are writable

Here in this example, the nifhForward and nifhReverse folders will store the seuqnces that do not mathc the 16S forward and reverse primers respectively  

### Forward sequences

<code> perl separate-sequences-by-primers.pl --bbmappath ~/Downloads/bbmap -p GTGYCAGCMGCCGCGGTAA -m 16SForward -u not16S_Forward Forward/*.gz </code>

### Reverse sequences

<code> perl separate-sequences-by-primers.pl --bbmappath ~/Downloads/bbmap -p CCGYCAATTYMTTTRAGTTT -m 16SReverse -u not16S_Reverse Reverse/*.gz </code>

## The fastq files need to gunzipped to uncompress the fastq files

### Forward
<code> gunzip 16SForward/* </code>

### Reverse
<code> gunzip 16SReverse/* </code>

