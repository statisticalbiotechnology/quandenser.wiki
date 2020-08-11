### Quandenser.feature_groups.tsv

Each block is a group of matched MS1 features, representing an analyte quantified across several runs. Each row is structured as:
```
file_id <tab> prec m/z <tab> charge <tab> rtime_uncalibrated <tab> intensity <tab> MS2_spectrum1;matching_error_probability,MS2_spectrum2;matching_error_probability
```

Here is an example with two groups of matched MS1 features (headers added for clarity):

| fileIdx | precursor m/z | charge  | retention time | intensity | consensus spectra & matching error probability |
|-|----------|---|----------|----------|---------------|
| 0 | 554.793701 | 2 | 19.854763  | 5496041.5  | 2296001;0.00873434544,5930401;0.00873434544 |
| 2 | 554.793274 | 2 | 19.8166027 | 5787633    | 2296001;0,5930401;0.031434238               |
| 2 | 554.794373 | 2 | 23.1193752 | 264400.812 | 2296001;0.191255093,5930401;0.191255093     |
| 3 | 554.79425  | 2 | 20.2651463 | 6838923.5  | 2296001;0,5930401;0                         |
| 4 | 554.794312 | 2 | 19.8541508 | 6657935    | 2296001;0,5930401;0.212764025               |
| 6 | 554.79364  | 2 | 19.9455547 | 4657065.5  | 2296001;0.0166400075,5930401;0.0166400075   |
| 7 | 554.793823 | 2 | 20.2395821 | 3786404    | 2296001;0.02161479,5930401;0.02161479       |
| 8 | 554.793945 | 2 | 19.8971615 | 4154320.25 | 2296001;0.0271711349,5930401;0.0271711349   |
| &nbsp; |          |   |          |          |               |
| 0 | 760.2199 | 1 | 7.449329 | 313840.7 | 0;0 |
| 0 | 760.2197 | 1 | 7.588816 | 439341.5 | 0;0.0185841322 |
| 0 | 760.2199 | 1 | 7.771616 | 174641.2 | 0;0.0204743743 |
| 0 | 760.2198 | 1 | 8.263292 | 260254.3 | 0;0.0293297768 |
| 0 | 760.2203 | 1 | 8.505181 | 527822.9 | 0;0.0179446936 |
| 0 | 760.2204 | 1 | 8.968894 | 105197.4 | 0;0.0318185091 |
| 1 | 760.22 | 1 | 7.190035 | 135357.4 | 0;0.00236356258 |
| 1 | 760.2203 | 1 | 7.93605 | 131749 | 0;0.0151944757 |
| 2 | 760.2197 | 1 | 8.802806 | 96599.77 | 0;0.00802779198 |
| 3 | 760.2202 | 1 | 7.846471 | 173482 | 0;0.0148342848 |
| 4 | 760.2202 | 1 | 6.97418 | 228263.7 | 0;0.0267062187 |
| 4 | 760.22 | 1 | 8.484617 | 273778.5 | 0;0.0189425945 |

Some remarks:
* If MS2_spectrum=0, as is the case in the second example above, no MS2 spectrum was available/assigned to this group of MS1 features. Multiple MS2 spectra can be assigned to a single group of features, which often happens when there are other peptide species in the isolation window (which are potential chimeric spectra).
* The consensus spectra identifiers correspond directly to the scan numbers in the `consensus_spectra/MaRaCluster.consensus.partX.ms2` file. To map them back to the original spectra in `maracluster_extra_features/MaRaCluster.clusters_p10.tsv`, note that the identifiers here were multiplied by 100 plus an one-based precursor identifier. E.g. `2296001` means it is the 1st precursor of the cluster with id `22960`.
* There are often multiple rows per feature and RAW file. Mostly, this is because the feature finder sometimes breaks up a peak into several MS1 features, for example when the chromatographic shape is not very clear. In some cases, it can also be the result of the clustering algorithm accidentally grouping together multiple peptide species.