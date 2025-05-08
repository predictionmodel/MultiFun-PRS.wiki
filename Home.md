Welcome to the MultiFun-PRS wiki!

# Overview of MultiFun and MultiFun-PRS
The MultiFun-PRS software supports the following key functionalities:
1. **Estimation of prior causal probabilities** by integrating multi-omics summary statistics with large-scale functional annotation data through the MultiFun framework.
2. **Functionally informed fine-mapping** using SuSiE to identify potential causal variants.
3. **Construction of polygenic risk scores (PRS)** within and across ancestries by leveraging fine-mapping results and summary statistics via MultiFun-PRS.
4. **Quantification of omics-specific contributions**, where MultiFun additionally provides the relative contribution of each omics layer to the set of potential causal variants for the phenotype of interest.

Detailed instructions for each task can be found on the corresponding wiki pages, accessible via the navigation menu on the right-hand side.


Here's a general overview of the MultiFun-PRS workflow:
# Typical MultiFun-PRS workflow
A typical MultiFun-PRS workflow consists of the following steps:
1. Leverage functional annotations and summary statistics to predict the prior causal probabilities.
2. Integrate the prior causal probability across multiple omics layers to generate a unified prior, referred to as MultiFun.
3. Perform functionally informed fine-mapping to identify potential causal SNPs using the MultiFun prior.
4. Construct a multi-omics-informed polygenic risk score, termed MultiFun-PRS.
