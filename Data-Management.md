As scientists, we often produce and analyze data. Rigorous data management goes a long way into improving the quality of our science. Below are important points to keep in mind.
## Track data _and_ code  
The general idea is to leave clear traces about _what code produced what data_ and _what code processed what data_. Both [`git-lfs`](https://git-lfs.github.com/) and git [`tags`](https://git-scm.com/book/en/v2/Git-Basics-Tagging) are great tools for this.
## Separate code that produces/collects data from code that analyzes it    
In practice, this means having at least two repositories. One to generate the data, and the other to analyze it. Since data are the common denominator between the two repos, this organization lends itself particularly well to having a data repository (assuming data are version controlled) embedded as a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) into both the data-production and the data-analysis repos.
## Tag data with unique _and_ memorable labels
As scientists, our data often undergoes many iterations. An example are the data produced and analyzed during a pilot experiment. Two concurrent ways of labelling data can help us handling them.
1. First, a unique machine-generated label for each dataset is important to avoid confusion later on. Timestamps in the form "YYYY_MM_DD_HH_mm" for file names are a good example. 
2. Secondly, a human-readable label is important to help us "think" about the data. Browsing through a list of files whose names are all timestamps is quite meaningless (and painful) to humans. However, a simple naming scheme of the form "pilot_1", "pilot_2", ... is already a bit more interpretable.

Note that mixing the two types of labels at the level of the file name is not ideal because the speed of iteration varies across levels. That is, I might produce three datasets in a single hour but only really care about one of them. In this scenario, it would make sense to only tag with a human-readable label the important dataset. [This repository](https://github.com/TheGoldLab/SingleCP_DotsReversal_Task/tags) offers an example of such scheme, where each dataset has a timestamp as its file name, but only important ones are tagged in git.
 
## Write a data dictionary
Whatever format you choose to store your data in, don't overlook the step of writing out your [data dictionary](https://www.usgs.gov/products/data-and-tools/data-management/data-dictionaries). In a nutshell, take the time to write a minimal description of your data that would allow another person to access and interpret it. For tabular data, explain the meaning of each _column_ and _row_, and list the value _type_, _range_ and _unit_ of each field. 

## Certify data
It is ideal to store, together with each dataset, its [checksum](https://en.wikipedia.org/wiki/Checksum), in order to guarantee its authenticity. The HDF5 file format offers [built-in checksum](http://docs.h5py.org/en/stable/high/dataset.html?highlight=fletcher32#fletcher32-filter) capabilities.  

# Resources
- [`git-lfs`](https://git-lfs.github.com/)
- [`Pachyderm`](https://pachyderm.io/)