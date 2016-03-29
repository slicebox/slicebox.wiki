As soon as one or more slicebox connections have been set up (cf. [[Managing Slicebox Connections]]), it is possible to send select image data and for collaborators to send data to you. When sending data, the relevant patients, studies or series are selected from the _Home_ view and marked for sending using the _Send_ list menu option. Past and present transactions (both sent and received images) can be monitored and browsed in the _Transactions_ view. This section will describe in detail the steps necessary to send data and how to monitor transactions.

#### Sending image data

Sending image data is carried out from the _Home_ view. First, find and select the appropriate patients, studies, series or flat series to send using any combination of filtering, sorting and working with the page size (cf. [[Browsing and Filtering Data]]). In the image below, the user has sorted the list of patients on patient name and is using the filter _00000_ to single out patients with single digit (anonymous) patient IDs. All such patients have then been selected.

![Selecting data to send](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-selection.png)

Using the list manu option _Send_, the user tells slicebox that the selected data should be sent to a collaborator. 

![Sending data](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-command.png)

A dialog appears with a list of all possible recipients. These are the slicebox connections defined in the _Boxes_ view (see [[Managing Slicebox Connections]]).

![Selecting a receiver to send data to](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-receivers.png)

After having selected a receiver, a second dialog appears. Images sent to any collaborator is always anonymized, unless already anonymous (as defined by the _patient identity removed_ (yes/no) DICOM attribute). In this stage, slicebox allows the user to customize how slicebox anonymizes the DICOM attribute _patient name_ (note that using the programmatic slicebox API, any attribute can be modified when sending data). The following image shows the default translation of patient names, which is the text _anon_ followed by a three digit sequence number starting at 001. 

![Reviewing anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-anon1.png)

This pattern is easily modified using the input fields at the top of the dialog. In the following image, the prefix is changed to _xyz project_ which hopefully is more meaningful to collaborators than _anon_. The numbering is changed to four digits.

![Customizing anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-anon2.png)

Another option is the empty mapping which can applied to all patients using the _Clear_ button at the bottom of the dialog.

![Default anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-anon3.png)

#### Monitoring transactions
