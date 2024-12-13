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

To merge the two .sam files of the Covey cultivar (to work with only one file for this cultivar in the following steps), I used the following commands (inside 2_minimap directory)?

Covey 1:   
```
samtools view -bS Covey_m64310e_211222_030952.sam > Covey_m64310e_211222_030952.bam
```
Covey 2:   
```
samtools view -bS Covey_m64310e_211228_221844.sam > Covey_m64310e_211228_221844.bam
```
Forest Pansy: 
```
samtools view -bS ForestPansy_PacBio_CLR.sam > ForestPansy_PacBio_CLR.bam
```
```
-bS: Converts SAM to BAM
```
Then, I sorted the .bam files?

```
samtools sort Covey_m64310e_211222_030952.bam -o Covey_m64310e_211222_030952_sorted.bam
```
```
samtools sort Covey_m64310e_211228_221844.bam -o Covey_m64310e_211228_221844_sorted.bam
```
```
samtools sort ForestPansy_PacBio_CLR.bam -o ForestPansy_PacBio_CLR_sorted.bam
```
To merge the sorted .bam files from the two run from Covey, I used the following command:

```
samtools merge Covey_merged.bam Covey_m64310e_211222_030952_sorted.bam Covey_m64310e_211228_221844_sorted.bam
```

Thus, for the downstream analyses, I used the following files:

For Covey cultivar: Covey_merged.bam file (merged and sorted alignment data for all Covey runs)
For Forest Pansy cultivar: ForestPansy_PacBio_CLR_sorted.bam file (the sorted BAM file for the Forest Pansy alignment).

To calculate metrics such as total number of reads, average read length, and coverage, I used Samtools and performed the following steps:

For Covey: 
```
samtools view Covey_merged.bam | wc -l
```
Number of reads: 4,881,740 reads

Average read length = 5,411.33 bp

Command: 
```
samtools view Covey_merged.bam | awk '{sum+=length($10)} END {print "Average read length =", sum/NR}'
```
Total Bases: 4,881,740 × 5,411.33 = 26,427,947,034.2 bp = 26.43 billion bp
(Total Bases = Total Reads × Average Read Length)

For Forest Pansy:
```
samtools view ForestPansy_PacBio_CLR_sorted.bam | wc -l
```
Number of reads: 4,365,189 reads

Average Read Length: 5,664.48 bp

Command: 
```
samtools view ForestPansy_PacBio_CLR_sorted.bam | awk '{sum+=length($10)} END {print "Average read length =", sum/NR}'
```
Total Bases: 4,365,189 × 5, 664.48 = 24,742,066,703.52 bp = 24.74 billion bp

I used the estimated haploid genome size for _Cercis canadensis_, based on Stai et al. 2019: approximately 367 Mbp. 

Then, I calculate the genome coverage as follows:

Coverage = Total Bases/Genome Size: 

Coverage for Covey = 26,427,947,034.2 / 367,000,000 = 72.0x
Coverage for Forest Pansy = 24,742,066,703.52 / 367,000,000 = 67.4x 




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