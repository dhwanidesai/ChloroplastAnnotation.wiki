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

The above step of scanning by primers will result in sequences matching the 16S primers in each sample file being copied to the 16SFoward and 16SReverse folders. 

Next, we need to pair up the forward and reverse files for each sample, so that they have the same sequences IDs. Unpaired seuqnce ID in Forward and Reverse will be discarded.
We use the shell script filteredCommonPEreads.sh for this purpose

You could use it individually for each pair of forward and reverse files OR 
run through all samples using listfiles and a Perl one-liner (recommended)

### One pair of samples at a time using shell script

<code> filteredCommonPEreads.sh C0375_ACAGTG_L001_R1_001-cleaned.fastq C0375_ACAGTG_L001_R2_001-cleaned.fastq <\code>

### All samples using a listfile and Perl one-liner
The listfile should have both forward and reverse files for each sample (one sample per line) separated by "\t"
Example:
Sample1_R1.fastq \t Sample1_R2.fastq
Sample2_R1.fastq \t Sample2_R2.fastq
.
.

<code> ls -1 16SForward/*R1* > 16SForward_R1-files.list </code>
<code> ls -1 16SReverse/*R2* > 16SReverse_R2-files.list </code>
<code> paste 16SForward_R1-files.list 16SReverse_R2-files.list > fastq-files-for-matching.list </code>
<code> perl -e '$file=shift;open(F,$file);while ($line=<F>){chomp $line;@temp=split("\t",$line);system("./filteredCommonPEreads.sh $temp[0] $temp[1]")}' fastq-files-for-matching.list </code>

# The above pairing up step will result in matched forward and reverse files for each sample in the 16SForward and
# 16SReverse folders respectivley
# Now, we need to remove or trim  the primer sequences from the samples using the program cutadapt as mentioned at the link below
# https://github.com/LangilleLab/microbiome_helper/wiki/DADA2-16S-Chemerin-Tutorial
# Thsi step would require the GNU unix utility Parallel and the program cutadapt to be installed 

########################

parallel --link --jobs 24 'cutadapt --pair-filter any --no-indels --discard-untrimmed -g GTGYCAGCMGCCGCGGTAA -G CCGYCAATTYMTTTRAGTTT -o primer_trimmed_fastqs/{1/}.gz -p primer_trimmed_fastqs/{2/}.gz {1} {2} > primer_trimmed_fastqs/{1/}_cutadapt_log.txt' ::: 16SForward/*R1*matched* ::: 16SReverse/*R2*matched*

  
