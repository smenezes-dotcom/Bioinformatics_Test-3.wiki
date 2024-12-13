ISAAC was used for all computational steps. The raw data is located in the folder smenezes@login2.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata.

**Obs.:** Since I had several troubles with some scripts and commands, and I was creating several folders and renaming the files throughout the attempts, I created a final folder called "final_report" where I placed all the final files important for this study, organized within the respective sub-folders. I chose to do it this way, so as not to affect the original locations of the folders generated initially.

To work on this project, I downloaded the reference genome fasta file and the gene annotation (gff3) file for Cercis canadensis from Phytozome and saved these files on my personal computer.

Then, I created a new directory on /lustre/isaac/proj/UTK0318/final_project/analysis/ by using the following commands:
```
mkdir smenezes
cd smenezes
```

Then, I created a new directory to save the files with raw data to be analyzed:
```
mkdir 1_rawdata
cd 1_rawdata
```

Then, I copied the files with the reference genome information for that directory:

```
scp /home/mobaxterm/Desktop/Bioinformatics/Final_project/Ccanadensis_705_V3.1.gene.gff3 smenezes@login2.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata
```

```
scp /home/mobaxterm/Desktop/Bioinformatics/Final_project/Ccanadensis_705_V3.0.fa smenezes@login2.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata
```
To make a symbolic link for the two cultivars files, I used the following commands:

```
ln -s /lustre/isaac/proj/UTK0318/final_project/raw_data_redbud_pacbio/Covey_m64310e_21122* .
ln -s /lustre/isaac/proj/UTK0318/final_project/raw_data_redbud_pacbio/ForestPansy_PacBio_CLR.fasta
```
Since the provided files for the Covey cultivar were two .BAM files, and I need the .fastq file to perform the alignment to the reference genome, I used the following commands to convert the two .bam files provided in .fastq files using samtools:

```
conda install -c bioconda samtools
```
```
samtools fastq Covey_m64310e_211222_030952.hifi_reads.bam > Covey_m64310e_211222_030952.fastq
samtools fastq Covey_m64310e_211228_221844.hifi_reads.bam > Covey_m64310e_211228_221844.fastq
```
To evaluate the lenght of the reference genome, I used the following commands to run samtools:

```
module load samtools
samtools faidx Ccanadensis_705_V3.0.fa
```
Then, I used the following command:

```
awk '{if($1 !~ /^>/) total+=length($0)} END {print "Total genome length:", total}' Ccanadensis_705_V3.0.fa
```

I created a new directory inside to run minimap2:
```
mkdir 2_minimap2
cd 2_minimap2
```
*Then, I used the following script to do the alignment to the reference genome:

For the file Covey_m64310e_211222_030952.fastq (nano file "Covey_run1"):
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=smenezes@utk.edu
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 48 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Covey_m64310e_211222_030952.fastq > /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/2_minimap2/Covey_m64310e_211222_030952.sam
```
```
sbatch Covey_run1
```
For the file Covey_m64310e_211228_221844.fastq (nano file "Covey_run2"):
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=smenezes@utk.edu
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 48 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Covey_m64310e_211228_221844.fastq > /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/2_minimap2/Covey_m64310e_211228_221844.sam
```
*

For the file ForestPansy_PacBio_CLR.fasta (nano file "ForestPansy_minimap2"):
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=smenezes@utk.edu
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-pb -t 48 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/ForestPansy_PacBio_CLR.fasta > /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/2_minimap2/ForestPansy_PacBio_CLR.sam
```
```
sbatch ForestPansy_minimap2
```