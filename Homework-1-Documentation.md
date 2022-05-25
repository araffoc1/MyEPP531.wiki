We first need to log into our centaur account. I do this by using `ssh` and then using the code `araffoc1@centaur.ag.utk.edu`. This will prompt me to type in my password in which it will log me in. 

We will then need to cd into the correct directory to start this project `cd /pickett_shared/teaching/EPP531_May2022/analyses`. We can check to see that we are in the correct spot by using `pwd` or use `ls` to see what is inside that folder.

Once we are in the analyses file, we will need to make a new directory for our homework and then cd into it. 
`mkdir araffoc1-hw1`
`cd araffoc1-hw1`

We then need to make a specific folder within this directory for our homework.
`mkdir 1_fastqc_raw_data_hw1`
`cd 1_fastqc_raw_data_hw1`

We need to copy the specific file assigned to each of us over to our own directory. The files are already uploaded into `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta`. The sample that I will be analyzing is SRR6922233.

We can look inside that specific folder to see what is inside and how the data is arranged, `cd ../../../raw_data/Solenopsis_invicta/`.

We need to copy over the correct files to use, but to do that we need to be in the correct directory, so we first want to `cd` and then `cd /pickett_shared/teaching/EPP531_May2022/analyses/araffoc1-hw/1_fastqc_raw_data_hw1`

We then want to create a soft link to the original files.
`ln -s ../../../raw_data/Solenopsis_invicta/SRR6922233_1.fastq`

We can check that this was successful by using `ls`.

We can then begin to run our fastqc. First we will need to load spack.
`spack load fastqc`

We can double check that it loaded and is working by using `fastqc -h`

Next, we can actually run fastqc. We need to create a new directory for this but we do not want to cd into it yet. 
`mkdir results`

We can `ls` into the results directory and our sample info should be in there. 

We now run the fastqc on the sample SRR6922233_1.fastqc. We are using 6 cores and we will output the .html and .zip files into the results folder.
`fastqc -t 6 -o results SRR6922194_1.fastq`

While it is running, it will show percentages as what stage of completeness it is. Once it is finished, we can `cd` into the results directory and `ls` to make sure our sample info is in there. 

We next need to open a new tab or terminal so we can place the information onto our desktop of our personal computer, not centaur.
`cd desktop`
`scp araffoc1@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/araffoc1-hw1/1_fastqc_raw_data_hw1/results/SRR6922233_1_fastqc.html .`

From here we want to copy our results back to the main directory. In order to do this we need to go back to the terminal that is linked with centaur. We will need to go to our `results` of the `1_fastqc_raw_data_hw1`. We can check that our fastqc .html and .zip are in our results by `ls`. From here we can `cp * ../../../../raw_data/Solenopsis_invicta/fastqc/`.

From here we need to double check that everything transferred over so we will need to use `cd` to get out of the results and then we need to `cd` into the fastqc directory. 
`cd /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc/`
We can then `ls` into that to check that our files uploaded. 


