Slicebox has a view for easy import of large quantities of DICOM image data. Imports are divided into *import sessions*. Each import session has a unique user defined name and logs the number of images imported, whether imported images already were present in slicebox, and the date and times when an import session was created and last updated. Images can be added to an import session at any time, and it is up to the user to divide imported images into import sessions that later makes it easier to trace the source of a particular image.

The first image shows the import view with no import sessions added.
![Import view](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-blank.png)

To add a new import session, click the add button and specify a descriptive name for the session. Here, the name indicates that files are imported from a particular USB external drive.
![Adding an import session](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-add.png)

Once the import session has been created, the list of sessions shows the created session with the following information
* **Name** The user defined name of the session
* **User** The name of the user who created the session
* **Imported** This is the total number of files that the user has attempted to import in this session
* **Added** This is the number of images actually added to slicebox. If an image was already present (based on patient name and ID along with study, series and SOP instance UIDs), the image data will be overwritten with the new data but not logged as added.
* **Rejected** The number of files that were not recognized as DICOM files. Any non-DICOM file added to an import session will be logged as rejected. Also, DICOM files not containing original image data, e.g. secondary capture files, will be rejected as such files commonly contain patient information in forms that cannot be tracked by slicebox. To import encapsulated data and secondary captures, use the programmatic API.
* **Created** The date and time this session was created
* **Updated** The date and time this session was last updated
![Added import session](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-added.png)

![Importing images in progress](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-progress.png)

![Images imported](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-done.png)

![Import session actions](https://raw.githubusercontent.com/slicebox/slicebox/develop/docs/images/sbx-import-actions.png)
