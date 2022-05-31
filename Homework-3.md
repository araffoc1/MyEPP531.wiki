We will first start by logging on into centaur by `ssh` and then `araffoc1@centuar.ag.utk.edu`. We will then use `/pickett_shared/teaching/EPP531_May2022/analyses`. I will then go into my homework folder by `cd araffoc1-hw`. I have already created a new directory in there called `hw3`. In there I will make a new directory `mkdir 3_gatk`. 

I then need to load java and samtools inside this directory and soft link my files that I need. 
`spack load /3gzrtef`
`spack load /r67soln`
`ln -s ../hw2/2_bwa/SRR6922233_sorted.bam`

Then I will need to load my reference genome as well.
`ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta`

I need to create read groups because I tried to run the codes with out them and it did not work. 
`head -n1 /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922233_1.fastq | cut -f 1 -d ' '`

`java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
AddOrReplaceReadGroups \
I=SRR6922233_sorted.bam \
O=SRR6922233_read_groups.bam \
RGSM=SRR6922233 \
RGLB=SRR6922233 \
RGPL=illumina \
RGPU=@6_2307_12951_39449_forward/1`

`samtools index SRR6922233_read_groups.bam`
`/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \
-I SRR6922233_read_groups.bam \
-M SRR6922233_metrics_dup.txt \
-O SRR6922233_sorted_dup_reads.bam`
Once all these codes have been run, we should successfully have created read groups. 

We will then start base recalibration.
`/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
-R UNIL_Sinv_3.0.fasta \
-I SRR6922233_read_groups.bam \
-O SRR6922233_Variant_raw.vcf`

I will now separate SNPs and Indels, but they each have different codes.
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
-R UNIL_Sinv_3.0.fasta \
-V SRR6922233_Variant_raw.vcf \
-select-type SNP \
-O SRR6922233_SNP_raw.vcf`

I then used the code `grep -v "#" SRR6922233_SNP_raw.vcf | wc -l` to find the total number of raw SNP's which was 21518.

`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
-R UNIL_Sinv_3.0.fasta \
-V SRR6922233_Variant_raw.vcf \
-select-type INDEL \
-O SRR6922233_Indel_raw.vcf`

Again, after running this code, i used the same code as above to count the number of SNP's, but with some minor changes. 
`grep -v "#" SRR6922233_Indel_raw.vcf | wc -l`. This gave us a total number of 3220 indels before filtering. 

Now I will filter the SNPs and Indels, but again will do so separately since there are different codes. 
 For filtering the SNPs:
`/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
-R UNIL_Sinv_3.0.fasta \
-V SRR6922233_SNP_raw.vcf \
-O SRR6922233_SNP_filtered.vcf \
-filter-name "QD_filter" -filter "QD < 2.0" \
-filter-name "FS_filter" -filter "FS > 60.0" \
-filter-name "MQ_filter" -filter "MQ < 40.0" \
-filter-name "SOR_filter" -filter "SOR > 4.0"`

Then I will use `grep -v "#" SRR6922233_SNP_filtered.vcf | wc -l` to find the number of filtered SNPs and in this case, it is the same number of not filtered SNPs.

For Indels:
`/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922233_Indel_raw.vcf \
        -O SRR6922233_Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"`

Then again to see the number of filtered Indels, I will use `-grep -v SRR6922233_Indel_filtered.vcf | wc -l`. In this case again, the number of Indels are the same as when they were unfiltered. 

We are now going to remove the filtered variants.
SNPs:
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922233_SNP_filtered.vcf \
        -O SRR6922233_BR_SNP_filtered.vcf`

Indels:
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922233_Indel_filtered.vcf \
        -O SRR6922233_BR_Indel_filtered.vcf`

We will then do another base recalibration for quality.
`/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R UNIL_Sinv_3.0.fasta  \
        -I SRR6922233_read_groups.bam  \
        --known-sites SRR6922233_BR_SNP_filtered.vcf \
        --known-sites SRR6922233_BR_Indel_filtered.vcf \
        -O SRR6922233_Recalibration_data.table`

We are then going to apply the base recalibration.
`/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922233_read_groups.bam \
        -bqsr SRR6922233_Recalibration_data.table \
        -O SRR6922233_BR_reads.bam`

Our next step is Variant Calling.
`/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922233_BR_reads.bam \
        -O SRR6922233_BR_Variant_raw.g.vcf \
        -ERC GVCF`











