Welcome to the MultiFun-PRS wiki!

# Overview of MultiFun and MultiFun-PRS
The MultiFun-PRS software can perform several tasks:
1. Computing prior causal probabilities based on leveraging multi-omics summary statistics and large functional annotations, using MultiFun.
2. Functionally-informed fine mapping using SuSiE, identifying potential causal variants.
3. Leveraging fine mapping and summary statistics to improve polygenic risk scores (PRS) within and across ancestries, using MultiFun-PRS. 
4. In addition, the MultiFun provides the proportion of each omics contribution to the potential causal variants of the interested phenotype.

You can find detailed instructions for each of these tasks on the relevant wiki page (using the menu on the right hand side). 


Here's a general overview of the MultiFun-PRS workflow:
# Typical MultiFun-PRS workflow
A typical MultiFun-PRS workflow consists of the following steps:
1. Leverage functional annotations and summary statistics to predict the prior causal probabilities.
2. Integrate the prior causal probability across multiple omics layers to generate a unified prior, referred to as MultiFun.
3. Perform functionally informed fine-mapping to identify potential causal SNPs using the MultiFun prior.
4. Construct a multi-omics-informed polygenic risk score, termed MultiFun-PRS.
