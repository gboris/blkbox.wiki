```
#sh shell_submit.sh

module load borgue/R/3.2.3
#module load gi/java/jdk1.7.0_45

#input1 is the type of dataset (pos, neg, gen, alo, bee, vee, iiz)
#input2 is the FS method randomforest kknn bartmachine party GLM PamR nnet SVM party PamR SVM GLM PamR SVM party nnet
#input3 is the repitition of the prior

input1="VEE"
input4=0.5
cores=4
# let input4=(${cores} \* 8000)

#looping through datasets
#after "in" in line below list as many as needed e.g POS NEG ALO BEE VEE IIZ
#for input1 in POS_1k POS_3k POS_5k POS_10k POS_50k POS_100k NEG_1k NEG_3k NEG_5k NEG_10k NEG_50k NEG_100k ALO VEE BEE IIZ; do
# for input1 in GEN_1k GEN_3k GEN_5k GEN_10k; do
# for input1 in VEE BEE IIZ; do
#for input1 in NEG_1k NEG_3k NEG_5k NEG_10k; do
#for input1 in ALO; do
#for input1 in IIZ BEE NEG_5k NEG_10k; do
#for input1 in POS_3k POS_5k POS_10k; do
#for input1 in CRI HKI HRI PKI PRI; do
#for input1 in PRG; do
#looping through datasets
#after "in" in line below list as many as needed e.g POS NEG ALO BEE VEE IIZ
#for input1 in CKI CRG CRI HKI HRG HRI PKI PRG PRI RRG; do
for input2 in xgboost GLM PamR SVM randomforest party ; do
        #looping through various AUCs of each dataset
        for input4 in $(seq -w 0 0.1 1); do
                #looping through reptitions of each dataset
                for i in $(seq -w 1 1 10); do
                                        #making a shell script for the submission of a R script
                                        echo "time Rscript --max-ppsize=500000 ../BlackBoxNCV.R ${input1} ${input2} ${i} ${input4}" > ./${input1}/${input1}_${input2}_${$
                                        #navigate to a directory specific to the dataset of interest
                                        cd ./${input1}/;
                                        #submit the job of interest
                                        #qsub -N        $input1"_"$input2"_"$i -l h_vmem=8G,mem_requested=8G -cwd -pe smp $cores -V -b y bash ./${input1}_${input2}_${i}$
                                        qsub -N $input1"_"$input2"_"$i -l h_vmem=8G,mem_requested=8G -cwd -P ParkinsonsDiseaseandNeurodegeneration -pe smp $cores -V -b $
                                        #append a line to the shell script to measure the usage of the process
                                echo "qstat -j \$JOB_ID | grep usage" >> ./${input1}_${input2}_${i}_${input4}.sh;
                                        #return to the directory prior
                                        cd ..;
                done
        done
done

#ALO BEE VEE IIZ GEN
```