Acquisition centres send a single imaging dataset per subject. A dataset shall be uploaded as a ZIP files containing the following folders, each folder contains a single sequence in the form pseudonymized DICOM files.

MRI sequences
=============

|   | Sequence                                      | Folder name |
|---|:----------------------------------------------|:------------|
| 1 | Scout image                                   | **SCOUT**   |
| 2 | Site specific calibration scans, if necessary | ✗           |
| 3 | 3D T1 weighted volume                         | **T1w**     |
| 4 | Resting state fMRI                            | **rest**    |
| 5 | B0 mapping, if available                      | **B0_map**  |
| 6 | DTI                                           | **dti**     |
| 7 | DTI - reversed                                | **dti_rev** |
| 8 | 2D fast FLAIR                                 | **FLAIR**   |
| 9 | 2D T2 weighted                                | **T2w**     |
