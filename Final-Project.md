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
For Covey 1: Covey_m64310e_211222_030952

nano file Covey_run1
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
minimap2 -ax map-hifi -t 47 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_pro$
```

For Covey run 2: Covey_m64310e_211228_221844

nano file Covey_run2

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
minimap2 -ax map-hifi -t 48 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_pro$
```
For ForestPansy: ForestPansy_PacBio_CLR.fasta 

nano file ForestPansy_minimap2:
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
minimap2 -ax map-pb -t 48 /lustre/isaac/proj/UTK0318/final_project/analysis/smenezes/1_rawdata/Ccanadensis_705_V3.0.fa /lustre/isaac/proj/UTK0318/final_proje$
```
```
sbatch ForestPansy_minimap2
```

To merge the two .sam files of the Covey cultivar (to work with only one file for this cultivar in the following steps), I used the following commands (inside 2_minimap directory):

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

For the detection of SVs in each cultivar, I used CuteSV tool:

I created a new directory and moved all the necessary files for this directory:

```
Mkdir 3_cutesv
```
Then, I indexed the sorted .bam files for each cultivar, to generate the .bai files required to run cutesv:

Commands:
```
samtools index ForestPansy_PacBio_CLR_sorted.bam
```
```
samtools index Covey_merged.bam
```
Command to install:
```  
conda install -c bioconda cutesv
conda activate cutesv
```

Commands installing the dependencies to run cutesv:
```
conda create -n cutesv-env python=3.8
conda activate cutesv-env
conda activate cutesv
conda install -c bioconda cutesv samtools bcftools bedtools
```

Then, I created nano files for the script for each cultivar:

For Covey:
nano file cutesv_Covey.slurm

Script:
```
#!/bin/bash
#SBATCH -J cutesv_Covey
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 2:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=smenezes@utk.edu


# Load the conda environment
eval "$(conda shell.bash hook)"
conda activate cutesv

# Create output directory for results if it doesn't exist
mkdir -p Covey_work_dir

# Run cuteSV with the appropriate parameters for the Covey cultivar
cuteSV \
--max_cluster_bias_INS 1000 \
--diff_ratio_merging_INS 0.9 \
--max_cluster_bias_DEL 1000 \
--diff_ratio_merging_DEL 0.5 \
--threads 10 \
--genotype \
Covey_merged.bam \
Ccanadensis_705_V3.0.fa \
Covey_sv.vcf \
./Covey_work_dir \
--retain_work_dir
```
For Forest Pansy:

nano file cutesv_ForestPansy 

Script:
```
#!/bin/bash
#SBATCH -J cutesv_ForestPansy
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=smenezes@utk.edu

# Load the conda environment
eval "$(conda shell.bash hook)"
conda activate cutesv

# Create output directory for results if it doesn't exist
mkdir -p ForestPansy_work_dir

# Run cuteSV with settings tailored for PacBio CLR data
cuteSV \
    --max_cluster_bias_INS 100 \
    --diff_ratio_merging_INS 0.3 \
    --max_cluster_bias_DEL 200 \
    --diff_ratio_merging_DEL 0.5 \
    --threads 10 \
    --genotype \
    ForestPansy_PacBio_CLR_sorted.bam \
    Ccanadensis_705_V3.0.fa \
    ForestPansy_sv.vcf \
    ForestPansy_work_dir
```
Then, I used the .vcf files generated by CuteSV for analyses in SURVIVOR:

```
mkdir 4_survivor
cd 4_survivor
```

To merge the .vcf files:
```
~/miniforge3/envs/survivor/bin/SURVIVOR merge vcf_list.txt 1000 2 1 1 0 30 merged_sv.vcf
```
```
conda create -n survivor bioconda::survivor
conda activate survivor
```
Output: merged_sv.vcf

To see the stats results:

For Covey:

```
SURVIVOR stats Covey_sv.vcf -1 -1 -1 Covey_sv.vcf.stats
```
Reults:
Len     Del     Dup     Inv     INS     TRA    UNK
0-50bp  4667    2       0       4061    5157   0
50-100bp        3224    3       2       2839   0        0
100-1000bp      7441    33      50      6589   0        0
1000-10000bp    4130    124     60      3507   0        0
10000+bp        1017    237     30      96     0        0

For Forest Pansy:

```
conda create -n survivor bioconda::survivor
conda activate survivor
SURVIVOR stats ForestPansy_sv.vcf -1 -1 -1 ForestPansy_sv.vcf.stats
```

Results:

Len     Del     Dup     Inv     INS     TRA    UNK
0-50bp   6596    0       0       5773    4999   0
50-100bp        4821    0       3       4015   0        0
100-1000bp      12344   12      54      9761   0        0
1000-10000bp    5127    92      59      4604   0        0
10000+bp        957     179     21      157    0        0

To identify SVs in the two QTLs of interest, I used Bedtools with the merged_sv.vcf file generated by SURVIVOR:

```
mkdir 5_bedtools
cd 5_bedtools
```

Then, I created the .bed files for each QTL region:

Leaf Color QTL location: Chr03:38376744-38442126

```
echo -e "Chr03\t38376744\t38442126" > leaf_color_qtl.bed
```
Weeping Architecture QTL location: Chr06:38174529-41323323

```
echo -e "Chr06\t38174529\t41323323" > weeping_architecture_qtl.bed
```

To mapping SVs to the QTLs, I performed the following steps using Bedtools intersect:

Command:

```
bedtools intersect -a merged_sv.vcf -b leaf_color_qtl.bed -header > leaf_color_qtl_sv.vcf
```
```
bedtools intersect -a merged_sv.vcf -b weeping_architecture_qtl.bed -header > weeping_architecture_qtl_sv.vcf
```
Results in the outputs: 
leaf_color_qtl_sv.vcf 
weeping_architecture_qtl_sv.vc

To analyze the results, I used VCFtools:

```
conda install -c bioconda pyvcf
conda install -c bioconda vcftools
```

Then, I created a file in nano with script to analysis of leaf color QTL:

nano file: leaf_color_qtl_variant_frequency_script.py 

Script for leaf color:

```
import vcf
from collections import Counter

# Open the VCF file
vcf_reader = vcf.Reader(filename='leaf_color_qtl_sv.vcf')

# Counter for genotypes
genotype_counter = Counter()

# Iterate over the variants and count the genotypes
for record in vcf_reader:
    for sample in record.samples:
        genotype = sample['GT']
        genotype_counter[genotype] += 1

# Print the genotype frequencies
print(genotype_counter)
```
Output for QTL leaf color: 

Counter({'1/1': 12, '0/1': 8, '0/0': 2})


I created a file in nano with script to analysis of QTL weeping architecture:

nano file: weeping_architecture_qtl_variant_frequency_script.py

Script:

```
import vcf
from collections import Counter
# Open the VCF file
vcf_reader = vcf.Reader(filename='weeping_architecture_qtl_sv.vcf')
# Counter for genotypes
genotype_counter = Counter()
# Iterate over the variants and count the genotypes
for record in vcf_reader:
    for sample in record.samples:
        genotype = sample['GT']
        genotype_counter[genotype] += 1

# Print the genotype frequencies
print(genotype_counter)
```

Output for QTL weeping architecture: 

Counter({'1/1': 250, '0/1': 117, '0/0': 5})

The results were organized in Excel tables and I used I used matplotlib in Python to generate graphical visualization for Genotype distributions data:

```
conda install matplotlib
```

Then I created a nano file for leaf color: nano genotype_distribution_leaf_color.py

Script for leaf color: 

```
import matplotlib
matplotlib.use('Agg')  # Use a non-interactive backend
import matplotlib.pyplot as plt
import numpy as np
# Example data (replace this with your actual genotype distribution data)
genotype = ['1/1', '0/1', '0/0']
counts = [12, 8, 2]
# Create a bar plot
plt.bar(genotype, counts, color=['blue', 'orange', 'green'])
# Add labels and title
plt.xlabel('Genotype')
plt.ylabel('Frequency')
plt.title('Genotype Distribution for Leaf Color QTL')
# Save the plot to a file
plt.savefig('genotype_distribution_leaf_color.png')
# Optionally, you can also close the plot to free up memory
plt.close()
```

Then I created a nano file for weeping architecture: nano genotype_distribution_weeping_architecture.py

Script for weeping architecture:

```
import matplotlib.pyplot as plt
import vcf
from collections import Counter
# Open the VCF file for Weeping Architecture QTL
vcf_reader = vcf.Reader(filename='weeping_architecture_qtl_sv.vcf')
# Counter for genotypes
genotype_counter = Counter()
# Iterate over the variants and count the genotypes
for record in vcf_reader:
    for sample in record.samples:
        genotype = sample['GT']
        genotype_counter[genotype] += 1
# Print the genotype frequencies
print(genotype_counter)
# Plotting the results for Weeping Architecture QTL
genotypes = list(genotype_counter.keys())
counts = list(genotype_counter.values())
plt.figure(figsize=(8,6))
plt.bar(genotypes, counts)
plt.xlabel('Genotype')
plt.ylabel('Frequency')
plt.title('Genotype Distribution - Weeping Architecture QTL')
plt.savefig('genotype_distribution_weeping_architecture.png')
plt.show() 
```

Command to run:
 ```
python genotype_distribution.py
```

To evaluate if the SVs identified in the QTL regions overlap with Genes and Exons, I used Bedtools intersect to associate the former data with the reference genome annotation (.gff3 file): 

Leaf color QTLs:

Command for overlapping with Genes: 

```
wc -l leaf_color_qtl_sv_genes_overlap.txt
```
Results: 11 SVs overlap genes in the leaf color QTL region (Outpiut file: leaf_color_qtl_sv_genes_overlap.txt).

Command for overlapping with Exons: 
```
grep "exon" Ccanadensis_705_V3.1.gene.gff3 > exons.gff
bedtools intersect -a leaf_color_qtl_sv.vcf -b exons.gff -wa -c > leaf_color_qtl_sv_exons_overlap.txt
wc -l leaf_color_qtl_sv_exons_overlap.txt
```
Results: 11 SVs overlap exons in the leaf color QTL region (output file leaf_color_qtl_sv_exons_overlap.txt).

Weeping Architecture QTLs:

Command for overlapping with Genes: 

``` 
wc -l weeping_architecture_qtl_sv_genes_overlap.txt
```
Results: 186 SVs overlap with genes in the Weeping Architecture QTL (output file: weeping_architecture_qtl_sv_genes_overlap.txt).

Command for overlapping with Exons:

```
wc -l weeping_architecture_qtl_sv_exons_overlap.txt
```
Results: 186 SVs overlap with exons in the Weeping Architecture QTL region (output file weeping_architecture_qtl_sv_exons_overlap.txt).





 





