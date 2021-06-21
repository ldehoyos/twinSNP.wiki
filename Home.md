Author: Lucia de Hoyos 

Contact: luciadeh@gmail.com

# What is _twinSNP_
_twinSNP_ is an R package that incorporates the SNPsnap software in R.

twinSNP finds genetic variants that have similar characteristics to an input genetic variant. The characteristics that can be tailored are: 
* Minor Allele Frequency (MAF) e.g. `MAF=0.05`.
* SNPs in LD with your input SNP (LD buddies) e.g. `LDB=0.5`.
* Distance to nearest gene e.g. `DNG=0.5`.
* Gene density e.g. `GD=0.5`.

## Example Code
    library(data.table)
    setwd("C:/")

### Load the database
The database that is used in this example is downloaded from the snpSnap online server and saved as an RDS. Then, read in as an RDS.

    ## LOAD DATABASE
    myDatabase <- readRDS(file = "snpSnap_database.rds")
    colnames(myDatabase) <- c("snpID", "snp_maf", "gene_count", "dist_nearest_gene_snpsnap", "friends_ld05")


Another option is to read in the 2 data frames that are included in the package and contain the information of the snpSnap database from European ancestry and 0.5 LD cut-off.

    ## LOAD DATABASE with package
    myDatabase <- rbind(EURdata1, EURdata2)
    colnames(myDatabase) <- c("snpID", "snp_maf", "gene_count", "dist_nearest_gene_snpsnap", "friends_ld05")

### Load your variants
Load a file with a list of variants (CHR:BP). Then set is as a data frame, with the column name as 'input_snp'.

    ## LOAD TARGET VARIANTS TO BE MATCHED
    # Read the variants file, this
    myVars_file <- read.table("variableIDs.txt", stringsAsFactors = F, header = F)
    myVars <- data.frame(myVars_file , stringsAsFactors= F); colnames(myVars) <- "input_snp"

### Run the matching
Run the function SNPmatchXList to get your matches, and then save the output. This is highly recommended as the function takes around 15 minutes, in order to save time if you need to use this in future steps (e.g. for permutations).

    myMatches <- SNPmatchXList(database = myDatabase, inputSNPs = myVars , MAF = 0.05, GD = 0.5, DNG = 0.5, LDB =0.5) 
    # Around 15 minutes.

    save(myMatches, file = "SNPinfo.RData") # Very important to save it.

### Check if there are any SNPs unmatched

    which(lengths(myMatches) ==1) 
    #  make sure there are no matches empty
    #  this will also pop up if the file "input_snps_annotated_unmatched.txt"
    #  is created. Otherwise, there are no SNPs without a match.

### Futher analysis: permutations
You will obtain a vector, as long as your input SNPs (`myVars`), which contains, for each of your input SNPs, a SNPs with similar characteristics. This could be useful for example, if you want to test whether the GPS of a set of variants explains more variance due to the SNPs themselves or due to the genetic characteristics of those SNPs. In the latter case, you will then conclude that the SNPs are not significant but their characteristics.

    ## DO PERMUTATIONS
    p = permSNPs(SNPlist = myMatches, numSNPs = nrow(myVars))
    # Around 6 sec.

Not all the SNPs may have matches, therefore, if there are any SNPs that are missing a match, the program will substitute this by a SNP with similar characteristics to other of your input SNPs.