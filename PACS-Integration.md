Slicebox can receive image data from any DICOM node the netwok such as a _PACS_ (Picture Archiving and Communication Service) system. It can also send images to such systems. For receiving, slicebox can manage one or more _Service Class Providers_ (SCPs), which each can be thought of as a server waiting for incoming images. For sending, slicebox manages _Service Class Users_ (SCUs), each acting as a client of an SCP. PACS systems also acts as both SPCs and SCUs. This means that communication in any direction between slicebox and a PACS system or between two slicebox instances is possible. 

#### Managing Service Class Providers (SCPs)

#### Managing Service Class Users (SCUs)

#### Sending and Receiving Data