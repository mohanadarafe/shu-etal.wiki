# September 21, 2022 | LivingPark meeting

## Discussion

I have now implemented a script that runs the mRMR algorithm and extract the top 7 features. After observing the data, I noticed that the values are very large and that there is no discussion on how the features are normalized. This raised a couple questions:

- How does mRMR work?
- Does mRMRe library normalize data? If so, can we extract that data?

Additionally, we discussed the fact that we can't replicate the cohort exactly. I will have to look at archived data and see if it contains data that the paper may have used that is not accessible to us.

As for the ML stack, there is no discussion on cross-validation, therefore, we'd like to introduce the following variation:

- On each training fold, we perform mRMR to compute top features, normalize the top features and pass them to the SVM.

## Goals for next week
1. Check PPMI if there is archived UPDRS III data file.
2. Read about mRMR and understand how the algorithm works.
3. Read about how we can normalize the data.

# September 16, 2022 | Tristan, JB meeting

## Discussion

We were able to fix the issues I was having with the quality control bugs. No major updates on this call, I am working on getting the top radiomic features extracted from PyRadiomics.

# September 7, 2022 | LivingPark meeting

## Discussion

We discussed opportunities to include patients with pairs that are either in ON or OFF PDSTATUS (without mixing the two) in order to get a cohort closer to the one of _shu-etal_. 

Additionally, JB recommended that I set a protocol for the quality control of SPM segmentation. In order to accomplish this, I will speak to Jacob to see if he has any recommendations thanks to his experience.

Finally, I worked on some mini bugs and improvements for livingpark-utils. Those include:
- Fixing a bug in the ppmi_downloader that does not let one login
- Fixing mini bugs in the SPM process
- Add the option to display a certain mask for QC

## Goals for next week

1. Create a cohort with ON/OFF pairs
2. Download and play with mRMEe library
3. Fix bug in QC

# November 12, 2022 | Update

A lot to update compared to last journal entry!

## Things I got done:
1. QC completed
2. Successfully mapped 5 out of 7 features in the original study using PyRadiomics
3. Analysis on archived data

## Goals for next week
1. Book meeting with JB to verify doubtful list of MRI's
2. Implement normalization of data based on scanner (Paris paper)
3. Get results of SVM linear kernel
4. List 2 methods to vary per step and present them to Tristan & JB
