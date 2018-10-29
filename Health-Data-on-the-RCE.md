Goal of the RCE Organization

The goal of the reconfiguration of the RCE storage is twofold: first is ensuring that all research conducted is open, reproducible, and viewable by every member of the team. Second, is storing data used across the team in a way that allows for team members to easily find the data they need for their research, while minimizing duplicate versions of datasets used in multiple projects.

Health Data Organization

The ci3_health_data directory located in all NSAPH RCE users shared_space directory is the folder that contains all health data used by the team. 

The following is an example of the structure that is used to store analytic datasets used by the team. If John Doe requested a dataset containing Medicare cardiovascular hospitalizations from 2010-2011 it would be stored at the following path:

`ci3_health_data/medicare/cvd/2010_2011/doe`

In this path, the following are the meanings of each part of the path, this is the structure followed by all datasets in the ci3_health_data folder:
Ci3_health_data – parent directory
Medicare – data source
Cvd – condition of study
2010_2011 – years covered by data
Doe – lastname of original data requester
Within the directory we placed the following files should be placed:
The data requested in SAS and csv format
The original data request for the dataset
A data dictionary for the file
The sas code used to generate the data

These files are not always available for all datasets, as some data was generated before this structure was created. 

For a list of data currently available on the RCE please see the 'Health Data' tab in [this spreadsheet](https://docs.google.com/spreadsheets/d/1Cj8xfwzfDP1015SXKbQqO-q7Cbz2ffY8HSp4e5kMVa4/edit#gid=0). If you are adding data to the RCE, please be sure to add a line describing your dataset.


