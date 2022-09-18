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