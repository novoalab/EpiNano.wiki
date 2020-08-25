Welcome to the EpiNano wiki!

### Commands for Epinano 1.2 (hereafter referred to as Epi1.2)

The commands to use Epi1.2 to detect RNA base modifications with and without using machine learing can be foound in *test_data/make_predictions/run.sh* and *test_data/train_models/train_test.sh*.

The commands for reads mapping are the same as shown for previous Epinano versions. But we encourage users to try out different mapping parameters and alternative mappers, for instance, using graphmap2 instead of minimap2. 

Compared to previouse versions, we also intrduce new metrics, such as delta-errors and sum_errors. The former one capture the difference between paired modified and unmodified samples, while the later one combine mismatches ande indels (and transformed quality score as you wish). These two metrics are composed to overcom (supposedly but need more tests) biases in terms of types of errors introduced by different RNA modifications. We provided miscellaneous scripts *Epinano_make_delta.py* and *Epinano_sumErr.py* to compute them. We showcase the usage of these new metrics with pU modificaitons.  

### Commands for EpiNano 1.1
-------------------------------------------------------------------------------------------------------------------

The latest version of epinano was re-written in python3 and re-organized to avoid typing multiple commands as required by the [previous versions](https://github.com/enovoa/EpiNano/releases). 

* prepare reference transcriptome
```
samtools faidx transcriptome.fasta
java -jar picard.jar CreateSequenceDictionary R=transcriptome.fasta
```
* mapping reads to reference transcriptome (No trimming)
```
minimap2 -ax map-ont transcriptome.fasta sample.fastq | samtools view -hSb - | samtools sort -@ 4 - sample.bam 
samtools index sample.bam
```
* calling variants
```
samtools view -h -F 3844 sample.bam |  java -jar sam2tsv.jar -r transcriptome.fasta  > sample.tsv 

```
* compute per site/read variants frequencies 
```
python /path/to/TSV_to_Variants_Freq.py3 -f sample.tsv -t 10
```
More functional components will be added to add current intensity information from both albacore and guppy basecalled fast5 files. 
<br/>
<br/>
  
  
### Commands for the first version of EpiNano (version 1.0)
-------------------------------------------------------------------------------------------------------------------
The previous version of EpiNano was written in python2 and run in more steps than the new python3 version.

* To extract features from basecalled FASTQ files:
```
#1 trim the first and last few bad quality bases from raw fastq with NanoFilt (feel free to replace nanofilt with custome script)

cat MOD.fastq|./NanoFilt -q 0 --headcrop 5 --tailcrop 3 --readtype 1D --logfile mod.nanofilt.log > mod.h5t3.fastq
cat UNM.fastq|./NanoFilt -q 0 --headcrop 5 --tailcrop 3 --readtype 1D --logfile unm.nanofilt.log > unm.h5t3.fastq

#2 'U' to 'T' conversion

awk '{ if (NR%4 == 2) {gsub(/U/,"T",$1); print $1} else print }' mod.h5t3.fastq > mod.U2T.fastq
awk '{ if (NR%4 == 2) {gsub(/U/,"T",$1); print $1} else print }' unm.h5t3.fastq > unm.U2T.fastq

#3 mapping to reference using minimap2

minimap2 -ax map-ont ref.fasta mod.U2T.fastq | samtools view -bhS - | samtools sort -@ 6 - mod  && samtools index mod.bam
minimap2 -ax map-ont ref.fasta unm.U2T.fastq | samtools view -bhS - | samtools sort -@ 6 - unm  && samtools index unm.bam

#4 calling variants for each single read-to-reference alignment
## reads mapped to reverse strand of reference seqeucne will be flipped

samtools view -h mod.bam| java -jar sam2tsv.jar -r  ref.fasta  > mod.bam.tsv
samtools view -h unm.bam | java -jar sam2tsv.jar -r  ref.fasta  > unm.bam.tsv

#5 convert results from step 4 and generate per_read variants information; the input file can be splitted based on read into smaller files to speed this step up.

python2 per_read_var.py mod.bam.tsv > mod.per_read.var.csv
python2 per_read_var.py unm.bam.tsv > unm.per_read.var.csv

#6 sumarize results from step 4 and generate variants information according the reference sequences (i.e., per_site variants); the input file can be splitted based on ref into smaller ones to speed this step up.

python2 per_site_var.py mod.bam.tsv > mod.per_site.var.csv
python2 per_site_var.py unm.bam.tsv > unm.per_site.var.csv

#7 slide per_site variants with window size of 5, so that fast5 event table information can be combined

python2 slide_per_site_var.py mod.ref.per_site.var.csv > mod.per_site.var.sliding.win.csv
python2 slide_per_site_var.py unm.ref.per_site.var.csv > unm.per_site.var.sliding.win.csv
```
* To extract features from FAST5 files:
```
#1 extract event table from fast5 files; event table has 14 columns:
mean    stdv    start   length  model_state     move    weights p_model_state   mp_state        p_mp_state  p_A     p_C     p_G     p_T.
the meaning of these columns are explained at: https://community.nanoporetech.com/technical_documents/data-analysis/v/datd_5000_v1_revj_22aug2016/basecalled-fast5-files


python2 fast5ToEventTbl.py input.fast5 > output.event.tbl

#2 extract features needed (esp. current intensity) for downstream analyses.
The output contains the kmers and their centre base position (1-absed) in reads.

python2 event_tbl_feature_extraction.py output.event.tbl > output.event.tbl.features

#3 combine extracted features with per_read and per_site variants information

python2 fastq_len.py h5t3.fastq > h5t3.fastq.len
python2 adjust_read_base_positions.py  h5t3.fastq.len output.event.tbl.features number_of_chopped_leading_bases number_of_chopped_end_bases > output.event.tbl.features.readposition.adj.csv
python2 assign_current_to_per_read_kmer.py output.event.tbl.features.readposition.adj.csv per_rd_var.del.adjust.csv.summed.oneKmer_oneLine  > per_read.var.current.csv
python2 per_read_kmer_intensity_to_per_site_kmer_intensity.py per_read.var.current.csv per_site.varsliding.win.csv > per_site.var.current.csv
```
