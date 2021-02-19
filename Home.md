Welcome to the uvc wiki!

For toy example data and usage, please check https://github.com/genetronhealth/example-data/

By default, UVC uses 8 threads, and consumes approximately 2 GB of memory per thread. The speedup should scale linearly with the number of physical CPU cores used. The peak memory usage should scale linearly with the number of threads used.

Design philosophy:
1. Trust the aligner. UVC assumes that the alignment given by the aligner is very accurate. Therefore, UVC will neither re-align nor perform any assembly. If the alignment is not accurate, then the user can run the aligner again using a different set of alignment parameters (for example, higher gap opening penalty and lower gap extension penalty) or run a re-alignment software such as Abra2. We found that alignments tend to be very accurate if the alignment length is longer than 150 base pairs.
2. Let QUAL conforms to the VCF file format specifications. This is actually easy to say but hard to do. Suppose that a variant has a QUAL of 100, what does this mean? It means that we expect to see one false positive variant call that looks similar to this variant out of ten billion genomic positions. In order to be that confident, we really need to perform a lot of simulation, evaluation, etc. to be really sure that the empirical probability matches the QUAL of 100. Hopefully, it turns out that the empirical probability of a variant being false positive at high sequencing depth is inversely proportional to the cube (third power) of variant allele fraction. Therefore, the combination of a binomial model based on base qualities and a cubic-power-law model base on allele fractions is used by UVC to generate QUAL that conforms to the VCF file format specifications. 
3. Infer from extreme corner cases. Corner cases are often ignored. For example, regions with extremely high sequencing depth are often ignored, regions with extremely low sequencing depth are often ignored, variants with extreme strand bias are often ignored, regions with poor mapping quality are often ignored, reads without unique molecular identifiers (UMIs) are often ignored in a UMI assay, etc. However, UVC has different perspective regarding these outlier corner cases: these corner cases are actually easier to work with because only one variable has a strong effect. For example, at extremely high sequencing depth, base quality and read depth are irrelevant, leaving us with only allele fraction and mapping quality; at low mapping quality, base quality and sequencing depth are all irrelevant, leaving us with allele fraction and mapping quality; etc. Then, we can just combine the equations and formulas derived for these corner cases so that they are applicable to the general case. 

UVC has two important components:

1. Universality that establishes a one-to-one correspondence between variant allele fraction and probability of the variant being false positive.
2. Zero-inflated modeling of all NGS biases where zero denotes the frequentist null hypothesis of having no bias and nonzero denotes the Bayesian estimate of having some nonzero bias. 

