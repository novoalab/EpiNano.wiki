Welcome to the EpiNano wiki!

The commands below are based on the updated version of epinano, which was re-written in python3 and re-organized so as to avoid typing multiple commands. 

The previous version written in python2.7 are still available at https://github.com/enovoa/EpiNano/releases 

##### prepare reference transcriptome
```
samtools faidx transcriptome.fasta
java -jar picard.jar CreateSequenceDictionary R=transcriptome.fasta
```
##### mapping reads to reference transcriptome (No trimming)
```
minimap2 -ax map-ont transcriptome.fasta mod.fastq | samtools view -hSb - | samtools sort -@ 4 - mod.bam 
minimap2 -ax map-ont transcriptome.fasta unm.fastq | samtools view -hSb - | samtools sort -@ 4 - unm.bam 
samtools index mod.bam
samtools index unm.bam
```
##### calling variants
```
samtools view -h -F 4 mod.bam |  java -jar sam2tsv.jar -r transcriptome.fasta  > mod.tsv 2>err
samtools view -h -F 4 unm.bam |  java -jar sam2tsv.jar -r transcriptome.fasta  > unm.tsv 2>err
```

##### compute per site/read variants frequencies 
```
python /path/to/TSV_to_Variants_Freq.py3 -f sam.tsv -t 10
```
