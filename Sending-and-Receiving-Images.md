As soon as one or more slicebox connections have been set up (cf. [[Managing Slicebox Connections]]), it is possible to send select image data and for collaborators to send data to you. When sending data, the relevant patients, studies or series are selected from the _Home_ view and marked for sending using the _Send_ list menu option. Past and present transactions (both sent and received images) can be monitored and browsed in the _Transactions_ view. This section will describe in detail the steps necessary to send data and how to monitor transactions.

#### Sending image data

Sending image data is carried out from the _Home_ view. First, find and select the appropriate patients, studies, series or flat series to send using any combination of filtering, sorting and working with the page size (cf. [[Browsing and Filtering Data]]). In the image below, the user has sorted the list of patients on patient name and is using the filter _00000_ to single out patients with single digit (anonymous) patient IDs. All such patients have then been selected.

![Selecting data to send](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-selection.png)

Using the list menu option _Send_, the user tells slicebox that the selected data should be sent to a collaborator. 

![Sending data](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-command.png)

A dialog appears with a list of all possible recipients. These are the slicebox connections defined in the _Boxes_ view (see [[Managing Slicebox Connections]]).

![Selecting a receiver to send data to](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending-receivers.png)

After having selected a receiver, a second dialog appears. Images sent to any collaborator is always anonymized, unless already anonymous (as defined by the _patient identity removed_ (yes/no) DICOM attribute). In this stage, slicebox allows the user to customize how the DICOM attribute _patient name_ shall be anonymized (note that using the programmatic slicebox API, any attribute can be modified when sending data). The following image shows the slicebox standard mapping of patient names, which is the text _anon_ followed by a three digit sequence number starting at 001. 

![Reviewing anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending_anon1.png)

This pattern is easily modified using the input fields at the top of the dialog. In the following image, the prefix is changed to _xyz project_ (assuming that Springfield Public Hospital and Springfield Technical University is collaborating on a project named _xyz_). The numbering is changed to four digits.

![Customizing anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending_anon2.png)

Another option is the _default mapping_ which can applied to all patients using the _Clear_ button at the bottom of the dialog - a blank anonymous patient name yields the default mapping.

![Default anonymous patient names](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-sending_anon3.png)

The default mapping is different for anonymous data and for data containing patient health information. For already anonymized data, the patient name attribute is left intact and is propagated to the receiver. For data with patient health information the default mapping is _Anonymous \<Sex\> \<Age\>_ where _\<Sex\>_ and _\<Age\>_ is the patient's gender and age respectively taken from the DICOM attributes _Patient Sex_ and _Patient Age_. For a 45 year old male patient, the anonymous patient name using the default mapping is _Anonymous M 045Y_. 

Once anonymized patient names have been chosen, click _Ok_ to mark the selected data for sending. The _Home_ view will be visible again.

#### Monitoring transactions

When image data have been marked for sending, they are queued and sending commences as soon as the recipient is online. If the recipient becomes unavailable during transmission the transaction is paused until the receiver is back online. Sending large quantities of data is time consuming. In the _Transactions_ view, the progress can be monitored. In the following image, the result of sending the 9 patients (corresponding to 18 images) selected above is depicted.

![Transactions view](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-transactions-overview.png)

The single entry in the outgoing table shows that the transaction has finished and that 18 images were transferred. There are four possible states for a transaction, _waiting_, _processing_, _finished_ and _failed_. The current state of a transaction is visible in the _Status_ column of the outgoing and incoming lists of transactions. A _waiting_ transaction is waiting for the recipient to go online. A _processing_ transaction is currently sending data. A _finished_ transaction has successfully transferred all queued images. A _failed_ transaction was unsuccessful and should be retried. 

The _Incoming_ list of transactions shows transactions in which images have been received. In the image below, the same 18 images have been received twice from the collaborator _Springfield Public Hospital_. The _Added_ column shows how the number of images that were actually added to slicebox. Since the two transactions contantained the exact same images (with the same anonymous patient names), zero images where added in the second transaction. This information is helpful when collaborators by mistake or otherwise sends the same batch of images more than once.

![Two incoming transactions](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-transactions-incoming.png)

The list of _Incoming_ and _Outgoing_ transactions have the same two list menu commands that can be applied to one or more transactions. _Delete_ is used to remove transaction information. The corresponding images are not deleted. _Tag Series_ can be used to add to and remove tags from the series corresponding to the images received or sent. This is a powerful way of connecting image data in transactions to the _Home_ view. For instance, to delete all images of a specific transaction, add a unique tag to the series of the transactions using the _Tag Series_ menu option. Then switch to the _Home_ view. Filter the list for the created tag and remove all resulting images. 

![Menu options for transactions](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-transactions-actions.png)

A more detailed description of series tags is given in [[Getting Organized]].