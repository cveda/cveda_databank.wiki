We discuss software infrastructure for databank operations of the c-VEDA project.

## Recruitment and acquisition centres

The c-VEDA project is an accelerated and planned missing longitudinal study. Participants are organized into 3 age bands which may be administered different instruments:

| Age band ID | Age band name | Age range |
|:-----------:|---------------|----------:|
|      C1     | Children      |      6-11 |
|      C2     | Adolescents   |     12-17 |
|      C3     | Adults        |     18-23 |

The multiple recruitment and acquisition centres represent the socio-cultural diversity of India:
* 6 geographical regions
  * Punjab and adjoining states (PGIMER)
  * Eastearn Coalfields (KOLKATA)
  * Northeast India (IMPHAL)
  * Mumbai (MUMBAI)
  * Bengaluru & Mysore (MYSORE, NIMHANS, SJRI)
  * Chittoor (RISHIVALLEY)
* urban and rural areas

| ID | CENTRE      | Site                                                                            | Location                                                                         | MRI                                                                                                          |
|---:|-------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| 11 | PGIMER      | [Postgraduate Institute of Medical Education & Research](http://pgimer.edu.in/) | [Chandigarh](https://www.google.co.in/maps/place/Chandigarh), Punjab             | [Siemens Verio](https://www.healthcare.siemens.co.in/magnetic-resonance-imaging/3t-mri-scanner/magnetom-verio) |
| 12 | IMPHAL      | [Regional Institute of Medical Sciences](http://www.rims.edu.in/)               | [Imphal](https://www.google.co.in/maps/place/Imphal), Manipur                    | —                                                                                                            |
| 13 | KOLKATA     | [Regional Occupational Health Centre (Eastern)](http://www.nioh.org/instt/rohce.html),<br>[Indian Council of Medical Research](http://icmr.nic.in/)| [Kolkata](https://www.google.co.in/maps/place/Kolkata), West Bengal | [Siemens Trio](https://www.healthcare.siemens.co.in/magnetic-resonance-imaging/for-installed-base-business-only-do-not-publish/magnetom-trio-tim)  |
| 14 | RISHIVALLEY | [Rishi Valley Rural Health Centre](http://www.rvrhc.blogspot.com/)              | [Rishy Valley](https://www.google.co.in/maps/place/Rishi+Valley), Andhra Pradesh | —                                                                                                            |
| 15 | MYSORE      | [CSI Holdsworth Memorial Hospital](http://csihmh.com/)                          | [Mysuru](https://www.google.co.in/maps/place/Mysuru), Karnataka                  | [Philips Ingenia](http://www.philips.co.in/healthcare/product/HC781342/ingenia-30t-mr-system) |
| 16 | NIMHANS     | [NIMHANS](http://www.nimhans.ac.in/)                                            | [Bengaluru](https://www.google.co.in/maps/place/Bengaluru), Karnataka            | [Siemens Skyra](https://www.healthcare.siemens.co.in/magnetic-resonance-imaging/3t-mri-scanner/magnetom-skyra) / <br>[Philips Ingenia](https://www.philips.co.uk/healthcare/product/HC781271/ingenia-30t-cx) |
| 17 | SJRI        | [St. John's Research Institute](http://www.sjri.res.in/)                        | [Bengaluru](https://www.google.co.in/maps/place/Bengaluru), Karnataka            | —                                                                                                            |
| 18 | MUMBAI      | [Centre for the Study of Social Change](https://www.facebook.com/NGOCSSC/)      | [Mumbai](https://www.google.co.in/maps/place/Mumbai), Maharashtra                | —                                                                                                            |

## From acquisition centres to databank

* Acquisition centres collect clinical and environmental data using [Psytools](https://www.delosis.com/). The databank team download CSV files pseudonymized with _[[PSC1|Pseudonymization]]_ codes directly from the [Delosis server](https://psytools.delosis.com/sma/).
* Acquisition centres pseudonymize biological samples at the source using _[[PSC1|Pseudonymization]]_ codes. The c-VEDA biobank team collect samples and collate genetic data before sending them to the databank.
* Acquisition centres anonymize DICOM files before sending them to the databank. Again subjects are identified by their _[[PSC1|Pseudonymization]]_ code only.

## Databank operations

System software has been installed on the c-VEDA server as described in file **`/cveda/databank/framework/INSTALL.txt`**.

Application software has been deployed on the c-VEDA server under **`/cveda/databank/framework/cveda_databank`**:
```shell
cd /cveda/databank/framework
git clone https://github.com/cveda/cveda_databank.git
```
Databank operations, based on the above application software, are described in specific pages:
* [[Pseudonymization]]: generate _PSC1_ and _PSC2_ codes.
* [[Psytools]]: download and anonymize [Psytools](https://www.delosis.com/) questionnaires from Delosis servers.
* [Neuroimaging](https://github.com/cveda/cveda_mri/wiki): collect and process MRI data from acquisition centres.