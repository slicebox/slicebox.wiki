Managing large quantities of medical image data is hard. Files and folders are not suitable for both capturing the patient-study-series-image hierarchy inherent in the DICOM standard, and grouping data into projects and studies - especially since images may belong to more than one project. Slicebox organizes images hierarchically and supports filtering and sorting (see [[Browsing and Filtering Data]]) as well as a programmatic query API to find relevant data. Moreover, slicebox attaches three types of labels to each series, _Source_, _Tags_ and _Types_. Series types are mostly geared towards integrating slicebox with applications and is described in detail in [[Integrating with Applications]]; this section focuses on source and tags.

#### Series Source

For each series, slicebox automatically assigns a _series source_ which tells the user how the source entered this slicebox instance. Possible sources are

* **Import** - an import session where a user has imported DICOM files
* **User** - directly adding an image using the programming API (which includes authenticating as a particular user)
* **Box** - another slicebox instance. If a collaborator has sent you image data over a slicebox connection, this will be the source type of the corresponding series
* **Directory** - data added to a file system directory monitored by slicebox (see [[PACS Integration]].
* **SCP** - data sent from a PACS system or a similar DICOM node (see [[PACS Integration]]) 

Using _advanced filtering_ (see [[Browsing-and-Filtering-Data#advanced-filtering]]
#### Series Tags
