We first need to 'ssh' into our centaur terminal with 'araffoc1@centaur.ag.utk.edu'. From there we need to use the code '/pickett_shared/teaching/EPP531_May2022/analyses' to get into the correct directory.

From here we will 'cd' into our own personal homework file, in my case that is 'cd araffoc1-hw'.

Here we will make a new directory within this for homework 2, 'mkdir hw2'. We can check that this worked by using 'ls' to check within 'araffoc1-hw' to make sure that the hw2 directory was created. 

In the 'hw2', I will need to make a new directory for bwa so 'mkdir 2_bwa'

Within the '2_bwa' I will make another directory,
'mkdir Solenopsis_invicta_genome_index'.

We next need to link the bwa files that we will use as index. We need to link these files, 'ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .'

Now we need to go back into our '2_bwa' directory and we do that by 'cd ..' then to link the reads we need we will 'ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922233_1.fastq'. We can check this by 'ls' to make sure that we linked them correctly. 

From here we will need to load the tools for our bwa:
'spack load bwa' and 'spack load samtools@1.9'

In order to run our bwa we will need to use the following command:
'bwa mem -t 6 \
> Solenopsis_invicta_genome_index/UNIL_Sinv_3.0.fasta \
> SRR6922233_1.fastq \
> | samtools view -bSh \
> | samtools sort \
> -@ 6 \
> -o SRR6922233_sorted.bam'

Now we can run flagstat:
'samtools flagstat SRR6922233_sorted.bam > SRR6922233_sorted.stats'
'cat SRR6922233_sorted.stats'

Since we already created the .html file from yesterday's homework and I saved it on my desktop, I can just open that file and it will show me the information that I need to fill out the google sheet. 

