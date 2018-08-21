# Pre-processing to separate overlayed sequence files

We describe the protocol for chloroplast annotation using the current QIIME2 package, where, instead of OTUs, we identify actual denoised Sequence Variants with the Deblur method (https://github.com/biocore/deblur). This protocol is essentially based on the SOP described at the Microbiome Helper Wiki (Comeau et al., 2017) page: https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2

For obvious cost-saving reasons, our sequencing samples are often overlayed, i.e different samples are pooled and simultaneously sequenced in one run with different primer sequences. These primer sequences can later be used to separate the different types of sequences in the same sequencing run. So before we start with QIIME2, we have to do a bit of pre-processing to separate the reads into demultiplexed files. The 

