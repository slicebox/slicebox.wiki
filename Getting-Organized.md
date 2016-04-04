Managing large quantities of medical image data is hard. Files and folders are not suitable for both capturing the patient-study-series-image hierarchy inherent in the DICOM standard, and grouping data into projects and studies - especially since images may belong to more than one project. Slicebox organizes images hierarchically and supports filtering and sorting (see [[Browsing and Filtering Data]]) as well as a programmatic query API to find relevant data. Moreover, slicebox attaches three types of labels to each series, _Source_, _Tags_ and _Types_. Series types are mostly geared towards integrating slicebox with applications and is described in detail in [[Integrating with Applications]]; this section focuses on source and tags.

#### Series Source

For each series, slicebox automatically assigns a _series source_ which tells the user how the source entered this slicebox instance. Possible sources are

* **Import** - an import session where a user has imported DICOM files
* **User** - directly adding an image using the programming API (which includes authenticating as a particular user)
* **Box** - another slicebox instance. If a collaborator has sent you image data over a slicebox connection, this will be the source type of the corresponding series
* **Directory** - data added to a file system directory monitored by slicebox (see [[PACS Integration]].
* **SCP** - data sent from a PACS system or a similar DICOM node (see [[PACS Integration]]) 

Using _advanced filtering_ (see [[Browsing and Filtering Data#advanced filtering]]) in the _Home_ view, browsing can be restricted to show only series with the selected source(s). 

#### Series Tags

Series sources are assigned automatically, and series types (see [[Integrating with Applications]]) are assigned autmatically based on user-defined DICOM attribute rules. There is also a need for a manual way of grouping data. Enter series tags. One or more free-text tags can be assigned to each series. Such lables are suitable for marking series belonging to a particular study or which exist for a certain purpose. As mentioned above, typical series tags capture the names of studies or projects.

Tags can be assigned in two ways, either group-wise from the lists of patients, studies or series in the _Home_ view, or for a single series in the details view of for a selected series. The following images show how to manage tags for the currently selected series. In the first image, the part of the series details view where tags are managed is circled. In the second image, the tag _My First Project_ has been added and a second tag is being added. While adding tags, an autocomplete feature looks for previously added tags on for all series. This speeds up the tagging process and avoids adding the same tag more than once due to slight differences in spelling or capitalization.

![Manage series tags for a series](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-seriestags-details1.png)

![Adding a series tag with autocomplete](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-seriestags-details2.png)

The below images show managing tags for mulitple series at once. This is available from e.g. the _Home_ and _Transactions_ views. Select the patients, studies, series, transactions (etc.) of interest and select _Tag_ from the list menu. The dialog that appears shows existing tags among the selected series and their number. Add and/or remove tags as required.

![Managing series tags for multiple series](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-seriestags-multiple.png)

![Managing series tags for series in a transaction](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-seriestags-transaction.png)

As for series sources, _advanced filtering_ in the _Home_ view can be used to restrict browsing to show only series with the selected tag(s). 
