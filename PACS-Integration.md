Slicebox can receive image data from any DICOM node the netwok such as a _PACS_ (Picture Archiving and Communication Service) system. It can also send images to such systems. For receiving, slicebox can manage one or more _Service Class Providers_ (SCPs), which each can be thought of as a server waiting for incoming images. For sending, slicebox manages _Service Class Users_ (SCUs), each acting as a client of an SCP. PACS systems also acts as both SPCs and SCUs. This means that communication in any direction between slicebox and a PACS system or between two slicebox instances is possible. 

#### Managing Service Class Providers (SCPs)

SCPs can be added in the _SCP / SCU_ view in slicebox. Each SCP defines a channel which can be used to send data from a PACS system to slicebox and is defined by a user friendly name for internal slicebox use, an AE-title (up to 16 characters) used by the DICOM protocol to distinguish between services, and a port number (a positive integer below 65,536). In the below image, a connection for incoming data from a PACS system at Springfield University Hospital is being setup. The AE title to connect to in the PACS system is `SLICEBOX`, the hostname is that of the computer where slicebox is running, and the port number is chosen to be `34000`.

![Adding an SCP](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-pacs-scp1.png)

Arbitrarily many SCPs can be setup, and the list menu contains the option to shut down and remove selected SCPs.

#### Managing Service Class Users (SCUs)

#### Sending and Receiving Data