In this homework, we are going to run SNPeff.

We first need to create a new directory in our homework folder for this. 

`mkdir hw4`
`cd hw4`

We have to load java, and this is a different type than the one that we have been previously running. 
`spack load openjdk@11.0.8_10%gcc@8.4.1`


Now we will need our reference directory for SNPeff and the sequence that I have been using. 
`ln -s ../5_variant_calling/SRR6922233_BR_SNP_filtered.vcf* .
ln -s ../5_variant_calling/SRR6922233_BR_Indels_filtered.vcf* .
java -jar /pickett_centaur/software/snpEff/snpEff.jar download -v Solenopsis_invicta`

We can now run SNPeff.
`java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SNP_SnpEff.csv -s SNP_SnpEff.html SRR6922233_BR_SNP_filtered.vcf > SRR6922233_SNPs_snpeff.vcf
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats Indel_SnpEff.csv -s Indel_SnpEff.html SRR6922233_BR_Indel_filtered.vcf > SRR6922233_BR_Indels_snpeff.vcf`