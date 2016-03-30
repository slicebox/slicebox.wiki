Image data are always anonymized when sent to a collaborator or any other slicebox instance. To be able to reverse the anonymization, slicebox keeps records of how the most important DICOM attributes are translated in the anonymization process. Such records are useful for instance when your collaborator is referring to anonymous patient information and you wish to know which actual patients this corresponds to. Anonymization records are created for each series and contain the following attributes

* Created
* Patient Name
* Anonymous Patient Name
* Patient ID
* Anonymous Patient ID
* Study Description
* Accession Number
* Series Description
* Protocol Name

Internally, slicebox also keeps track of

* Patient Birth Date
* Study Instance UID
* Anonymous Study Instance UID
* Study ID
* Series Instance UID
* Anonymous Series Instance UID
* Frame of Reference UID
* Anonymous Frame of Reference UID

Each time slicebox receives anonymous image data, it is cross checked against the table of anonymization records. If the anonymous information present in the image data matches the anonymous information among the anonymization records, this means that the incoming data relates to patient information that originated from this slicebox instance. The anonymous DICOM attributes are then automatically replaced with non-anonymous data. In short, keeping track of anonymization records makes the anonymization process reversable. 

One useful application of this is the following. A hospital (H) is collaborating with a technical university (U) on methods for organ segmentation. H sends appropriate image data to U which are anonymized upon transmission. 