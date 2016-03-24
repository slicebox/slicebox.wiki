Once data has been imported into slicebox, it can be browsed from the home view. Selected patients, studies or series can be sent to collaborators, deleted, tagged, exported and many other things. This page describes how to browse and filter data in order to find the correct data set to process. 

The slicebox user interface uses a common component for lists. There are lists of patients, studies and series; PACS connections, transactions, users and many other. Each list support one or more of the following features

* Selecting a row
* Selecting all visible rows
* Displaying a list menu with various operations on selected rows
* Changing the page size
* Refreshing the list, useful when the underlying data is currently changing
* Sortable columns (by clicking on the column header)
* Filtering on table values (applies to all data, not just the visible rows)

The following image shows a list of patients where all these features are available.

![Slicebox list](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-list.png)

Slicebox offers two ways of browsing your DICOM data, the Patient-Study-Series hierarchical view and a flat view of all series, with study and patient information merged into each series (table row). The two tabs on the top of the left column of the image below selects between these.

![Slicebox list](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-home.png)

The Patient-Study-Series view initially contains a list of patients where each row corresponds to a unique patient name and patient ID combination. Clicking a row will select the corresponding patient and reduces the patient list such that it only contains the selected patient. At the same time, a list of studies for the selected patient will appear. Clicking a row in the list of studies will select the corresponding study and reduces the studies list to the selected study and opens a list of available series for the selected patient and study. When a series is selected, the right column of the home view will show information on the selected series. The below image show the home view when a patient, study and series has been selected.

![Slicebox list](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-home-selected-series-hierarchical.png)

Alternatively the same series can be selected in the flat series view as shown below.

![Slicebox list](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-home-selected-series-flat.png)

The series view column is divided into three tabs, "Images", "DICOM Tags" and "Details".