# Objective
VARI provided a VCF file from an investigator. The objective is to annotate every variant from the VCF file and querying the ExAC database to generate an annotated VCF file with Variant type, variant effect and depth. 
# Approach
There are several pipeline available for functionally annotate genetic variants. Most notable are [ANNOVAR](http://annovar.openbioinformatics.org/en/latest/), [vcfanno](https://github.com/sigven/gvanno), [gvanno](https://github.com/brentp/vcfanno) etc. A complete list of available piepline can be found in [SNP_annotation](https://en.wikipedia.org/wiki/SNP_annotation). I choose ANNOVAR as  it support ExAC database for annotation. 
# Pipeline
## Download ANNOVAR
Download the ANNOVAR from their link and used 
`tar xvfz annovar.latest.tar.gz `
to unpack the package. ANNOVAR is written in Perl and can be run as a standalone application on MacOX. 
## Download Database
In ANNOVAR, database can be directly retrieved from UCSC Genome Browser Annotation Database by `-downdb` argument.
I downloaded hg19 refGene and ExAC database: 

`perl annotate_variation.pl -buildver hg19 -downdb -webfrom annovar refGene humandb/`

`perl annotate_variation.pl -buildver hg19 -downdb -webfrom annovar exac03 humandb/`

## Convert VCF to ANNOVAR Input File
The `annotate_variation.pl` program requires a simple text-based format known as ANNOVAR input format. I converted the VCF file to VCF file with folowing code

`convert2annovar.pl  -includeinfo -allsample -withfreq -format vcf4 coding_challenge_final.vcf > samik.avinput>`

A total of 7000 locus in VCF file passed QC threshold, representing 6306 SNPs (4466 transitions and 1840 transversions) and 727 indels/substitutions. 
## Annotate Variation
This is the core program in the ANNOVAR pipeline. For genebased annotation with RefGene, I run the following code
`annotate_variation.pl -geneanno -buildver hg19 -dbtype refGene -outfile samik.refGene -exonsort samik.avinput humandb/`
while for comparison to ExAC database, I run the following command 

`annotate_variation.pl -filter -dbtype exac03 -buildver hg19 -outfile samik samik.avinput humandb/ -otherinfo `

The first command annotates the 7033 variants in coding_challenge_final.vcf file and classify them as intergenic, intronic, non-synonymous SNP, frameshift deletion, large-scale duplication, etc. The next program identifies a subset of variants in coding_challenge_final.vcf (convtered to samik.avinput) that are not observed in exac03 database and those that are observed with allele frequencies.
## Annoated VCF File Otuput 
Alternative to above approach, A single step annoation can be done using `table_annovar.pl` program. This program takes the input VCF file and generate a tab-delimited output file with many columns, each representing one set of annotations.Additionally, the program also generates a new output VCF file with the INFO field filled with annotation information. following are the codes: 

`perl table_annovar.pl coding_challenge_final.vcf humandb/ -buildver hg19 -out samik -remove -protocol refGene,exac03 -operation g,f -nastring . -vcfinput`

The output files i.e. samik.hg19_multianno.vcf and samik.hg19_multianno.txt are uploaded for review. The output txt file contains multiple columns. The Func.refGene, Gene.refGene, GeneDetail.refGene, ExonicFunc.refGene, AAChange.refGene columns contain various annotation on how the mutations affect gene structure. The ExAC* columns represent allele frequency in the all samples as well as sub-populations in the Exome Aggregation Consortium data sets.
