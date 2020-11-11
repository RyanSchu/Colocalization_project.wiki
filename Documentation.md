**coloc_project_functions.R.txt**

Source of R-script for the expanded coloc function. Save this text file onto your device locally, then use the source() function to specify the file path to this text file in order to run the contained functions to perform the analysis. 

**main()**

Main-wrapper function for coloc, through which we specify the dataset types and files, mode of analysis, and hypothesis rule for running the coloc function. 


_Within the Main Wrapper: _


**eqtl=""**

Specify the file path for the eQTL dataset for a specific trait. 

**gwas=""**

Specify the file path for the GWAS dataset for a specific trait. 

**mode=""**

Specify the mode of analysis to be done by coloc ("bse" for when you wish to use beta and standard error values, and "p" for when you wish to use p-values).

The coloc function can be run using either beta and standard error values (“bse”), or using p-values (“p”). It cannot run using both, so only one method may be specified for analysis. Choice of method will be based on the availability of these values in your dataset; for example, if your dataset only contains p-values, then chose the p-value method, "p". 

**eqtlGeneCol=**

Specify the column number containing the gene ID numbers from the eQTL dataset.

**eqtlSNPCol=**

Specify the column number containing the variant ID numbers from the eQTL dataset. 

**eqtlPvalCol=**

Specify the column number containing the p-values from the eQTL dataset (if these values are available, you do not need to specify the beta or standard error value columns; the code for the beta and standard error columns should be omitted).

**eqtlBetaCol=**

Specify the column number containing the beta (slope) values from the eQTL dataset (if these values and the standard error values are available, you do not need to specify the p-value column; the code for the p-value column should be omitted).

**eqtlSeCol=**

Specify the column number containing the standard error (slope_se) values from the eQTL dataset (if these values and the beta values are available, you do not need to specify the p-value column; the code for the p-value column should be omitted).

**eqtlSampleSize=**

Specify the column number containing the sample size numbers from the eQTL dataset.


**gwasSNPCol=**

Specify the column number containing the variant ID numbers from the GWAS dataset.

**gwasPvalCol=**

Specify the column number containing the p-values from the GWAS dataset (if these values are available, you do not need to specify the beta or standard error value columns; the code for the beta and standard error columns should be omitted).

**gwasBetaCol=**

Specify the column number containing the beta (effect size) values from the GWAS dataset (if these values and the standard error values are available, you do not need to specify the p-value column; the code for the p-value column should be omitted).

**gwasSeCol=**

Specify the column number containing the standard error value from the GWAS dataset (if these values and the beta values are available, you do not need to specify the p-value column; the code for the p-value column should be omitted).

**gwasSampleSize=**

Specify the column number containing the sample size numbers from the GWAS dataset.

**gwasMAFCol=**

Specify the column number containing the MAF (frequency) values from the GWAS dataset.


**outfile=""**  

Indicate what you wish to name the file of the output from the coloc analysis. 

**rule=""** 

Specify the posterior probability rule for the coloc analysis. 


_**Example:**_


Here, we want to determine if there is a single causal variant for two traits on any of the SNPs from a dataset containing genetic information from an African American sample. 

In this example, we will use the available p-values to perform the analysis:

     source("/Users/r/Desktop/coloc_project_functions.R.txt")


     main( eqtl=“/Users/r/Desktop/eQTL_AFA_tstat_Height.txt.gz",
 
     gwas="/Users/r/Desktop/GWAS_AFA_tstat_Height.txt.gz",

     mode="p",

     eqtlGeneCol=1, eqtlSNPCol=2, eqtlPvalCol=4, eqtlSampleSize=233,

     gwasSNPCol=1, gwasPvalCol = 7, gwasSampleSize=49796, gwasMAFCol=4,

     outFile="test_AFA_out.txt",

     rule=“H4>0.5")

_Output:_

     Running coloc using the pvalue method
     Reading in data
     Getting gene list
     637 genes found
     Processing GWAS
     Processing gene ENSG00000002549.8   1 / 637 
     9 snps found in GWAS and eQTL intersection for this gene
     [1] "using maf from gwas data set"
     PP.H0.abf PP.H1.abf PP.H2.abf PP.H3.abf PP.H4.abf 
     3.92e-20  9.28e-01  3.84e-23  8.36e-04  7.14e-02 
     .....

The output will contain the p-values for the five hypotheses tests that can be run using coloc. In this example, we would look at the p-values obtained for H3, which will tell us if an SNP is causal for these two traits on distinct variants. This analysis is performed on all of the genes contained in the dataset, of which we are able to test H3 for each of these genes. 

Sensitivity analysis plots will also be generated and saved locally as PDF files. These plots will be generated for genes that fulfill the H4 > 0.5 prior probability rule. This means that the results of this analysis for these genes pass the decision rule, and that we can subsequently test the hypotheses for these genes.  
      