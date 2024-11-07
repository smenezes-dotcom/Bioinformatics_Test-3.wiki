Question 1

I used the following command to create my directory and starts the test 3:

```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir smenezes
cd smenezes
```

Then I created the directory for genome assembly:

```
mkdir 1_flye
cd 1_flye
```

I used the following command to symbolic link to assemble the reads from the genome:

```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
```

Then, I used this command to install the Flye program which will be used to do the Assembly:

```
conda create -n flye bioconda::flye
conda activate flye
```

The next step was to use the following script to run flye:

```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mem=192G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=smenezes@utk.edu

eval "$(conda shell.bash hook)"
conda activate flye

flye --nano-raw microcitrus_australasica_nanopore.4.fastq --genome-size 331m --out-dir /lustre/isaac/proj/UTK0318/test3/analysis/smenezes/1_flye
 --threads 48
```

Then, I used nano for create and save the command to run flye using the following commands:

```
nano flye.qsh
sbatch
sbatch flye.qsh
```

Then I performed the statistical analysis using BBMap and BUSCO:

```
conda activate bbmap
stats.sh in=assembly.fasta > assembly_results_stats
```

Then, to run the compleasm analysis I create a new directory:

```
cd ..
mkdir 2_compleasm
cd 2_compleasm
```

The symbollic link to my flye fasta file is:

```
ln -s ../1_flye/assembly.fasta
```

To see the number of reads I used the following command:

```
grep -c "^@" microcitrus_australasica_nanopore.4.fastq
```

I used the following command to activate compleasm:

```
conda activate compleasm
```

I used the following script to run compleasm:

```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=smenezes@utk.edu
#SBATCH -e "stderr.%j.%N"

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download embryophyta
compleasm \
                run \
                -a assembly.fasta \
                -o assembly_results_compleasm \
                -t 10 \
                -l embryophyta
```
To save this script I used the following command in nano:

```
nano compleasm.qsh
```

To run the compleasm analysis, I used the following command:

```
sbatch compleasm.qsh
```

To see the results for compleasm analysis, I used the following command:

```
cd assembly_results_compleasm/
cat summary.txt
```
