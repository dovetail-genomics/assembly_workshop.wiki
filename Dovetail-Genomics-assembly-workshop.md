# Welcome!

In this workshop, the goal is to see how to use Omni-C data in different applications. The applications we will cover are


* Genome assembly with PacBio CCS (HiFi) data
* Scaffolding assembly with Omni-C data
* Polishing assembly with Omni-C data
* Calling SNPs with Omni-C data
* Phase SNPs with Omni-C data
* Haplotype assembly with Omni-C data


All the data has been prepared for you and the links to download that will be available for you as we move forward !

## Setting up the environment

We will use conda to set up the environment and get all the dependencies for this workshop. Please download environment.yaml file to your machine and run this command. 

`conda env create -f environment.yaml`

## Assembly with PacBio CCS data
For the assembly, we will use hifiasm from Heng Li's group. There're numerous other options, but this one is easy to install and latest to the party. First we will install `zlib` as it's one of the dependency and then install hifiasm as

```
sudo apt install zlib1g-dev
git clone https://github.com/chhylp123/hifiasm
cd hifiasm && make
``` 
At this point, we should have hifiasm binary inside the hifiasm folder. Now run hifiasm as follows on the CCS reads:

```
mkdir -p assembly
hifiasm/hifiasm -t 32 -r 2 -a 2 -o assembly/chr20 ccs_reads/chr20_ccs.fastq.gz
awk '/^S/{print ">"$2"\n"$3}' assembly/chr20.p_ctg.gfa | fold > assembly/chr20.p_ctg.fasta
```
This should take around 7 minutes with 32 cores. The file we will use for further analysis is `assembly/chr20.p_ctg.fasta`.

## Scaffolding assembly with Omni-C data

We will use SALSA2 to scaffold this assembly with Omni-C data. We will use the pre-aligned file to work with at this point. This file was generated with the following command
```
samtools faidx assembly/chr20.p_ctg.fasta
bwa index assembly/chr20.p_ctg.fasta
bwa mem -t 32 -5SP -T0 -R '@RG\tID:sample1\tSM:sample1' assembly/chr20.p_ctg.fasta omnic_reads/chr20_R1.fastq.gz  omnic_reads/chr20_R2.fastq.gz | samtools view -bS - > alignment.bam
bamToBed -i alignment.bam > alignment.bed
```
This should take around 10 minutes with 32 cores.

Now to run SALSA2, we would need python2.7. Let's create conda environment and install networkx dependency. 
```
conda create --name py2 python=2.7
pip install networkx==1.10
git clone https://github.com/marbl/SALSA.git
cd SALSA
make
```
Now we have everything to run SALSA2. 
```
cd ..
python SALSA/run_pipeline.py -a assembly/chr20.p_ctg.fasta -l assembly/chr20.p_ctg.fasta.fai -b alignment.bed -o SALSA_OUT -m yes -p yes -e DNASE
```
This step should take around 30 minutes. The resulting output will be chromosome 20, with the largest scaffold around 59 Mbp.

## Polishing assembly with Omni-C data

Polishing involves correcting small errors in the assembly using the pileup of reads. We will use Pilon software to polish this assembly with Omni-C data. But before using Pilon, we need to make sure a couple of things. First, the bam file should be sorted by coordinates and second, we should unset properly paired flags for the BAM file. The `reset_flags.py` script should do that for us. 
```
python reset_flags.py alignment.sorted.bam alignment.sorted.reflag.bam
samtools index alignment.sorted.reflag.bam
```
This would take around 8 minutes. Once that's done, running pilon is fairly simple. The command will be as follows:
```
java -jar -Xmx50G pilon-1.23.jar --genome assembly/chr20.p_ctg.fasta --unpaired alignment.sorted.reflagbam.bam  --output pilon/chr20 --diploid --fix bases --threads 16 --changes --targets utg000001l:1-1000000
```
Note here that we are only correcting for small errors (SNPs and Indels) with `--fix bases` option. Pilon can fill gaps, and correct larger errors by local reassembly. However, CCS data assembly is very high quality to begin with, so we don't need to correct for such errors. Also, we are running it here only for a small portion of the genome with `--targets` option in the interest of time.

## Calling SNPs with Omni-C data
Since Omni-C data exhibits similar coverage profile as standard Illumina PE libraries, we could use it for SNP calling. There are numerous tools available for SNP calling with Illumina data. Here, we will use GATK. To run GATK, first you need to create dict file for your reference genome as follows:
```
picard CreateSequenceDictionary  R=assembly/chr20.p_ctg.fasta O=assembly/chr20.p_ctg.dict
```
Then run GATK haplotypecaller as follows:
```
mkdir -p snps
./gatk-4.1.5.0/gatk HaplotypeCaller -R assembly/chr20.p_ctg.fasta  -I alignment.sorted.bam -O snps/raw.g.vcf.gz  -ERC GVCF  --native-pair-hmm-threads 1 --max-alternate-alleles 3  -contamination 0  -L   utg000001l:1-350000
```

Run Freebayes in parallel as follows
```
freebayes-parallel <(fasta_generate_regions.py assembly/chr20.p_ctg.fasta.fai 100000) 36 -f assembly/chr20.p_ctg.fasta alignment.sorted.bam  > snps/freebayes_variants.vcf
```
This should take around 16 minutes with 36 cores. If you want to run on a specific region, the command would be
```
freebayes -f assembly/chr20.p_ctg.fasta -r utg000001l:1-350000 alignment.sorted.bam  > snps/small.vcf
```

If you have a set of regions defined as confident regions, you can use `SelectVariants` utility from `gatk` to extract variants just in that region. 

## Phase SNPs with Omni-C data
Since Omni-C data has long-range links similar to Hi-C data, we can use that for chromosome-scale SNP phasing. The program we will use here is HapCUT2. 

## Haplotype assembly with Omni-C data
