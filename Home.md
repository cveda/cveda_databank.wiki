We shall describe in this wiki software usage for databank operations of the c-VEDA project.

Recruitment and acquisition centres
===================================

The databank team will collect, curate, and publish data from the following recruitment and acquisition centres:

| ID | CENTRE                                                               | Location                                                                         | MRI |
|---:|----------------------------------------------------------------------|----------------------------------------------------------------------------------|-----|
| 11 | [CHANDIGARH](http://pgimer.edu.in/)                                  | [Chandigarh](https://www.google.co.in/maps/place/Chandigarh), Punjab             |  ✓  |
| 12 | [MANIPUR](http://www.rims.edu.in/)                                   | [Imphal](https://www.google.co.in/maps/place/Imphal), Manipur                    |     |
| 13 | [KOLKATA](http://icmr.nic.in/)                                       | [Kolkata](https://www.google.co.in/maps/place/Kolkata), West Bengal              |  ✓  |
| 14 | [RISHIVALLEY](http://www.rishivalley.org/rural_health/overview.html) | [Rishy Valley](https://www.google.co.in/maps/place/Rishi+Valley), Andhra Pradesh |     |
| 15 | [MYSURU](http://csihmh.com/)                                         | [Mysuru](https://www.google.co.in/maps/place/Mysore), Karnataka                  |  ✓  |
| 16 | [NIMHANS](http://www.nimhans.ac.in/)                                 | [Bengaluru](https://www.google.co.in/maps/place/Bengaluru), Karnataka            |  ✓  |
| 17 | [SJRI](http://www.sjri.res.in/)                                      | [Bengaluru](https://www.google.co.in/maps/place/Bengaluru), Karnataka            |     |
| 18 | [MUMBAI](https://www.facebook.com/NGOCSSC/)                          | [Mumbai](https://www.google.co.in/maps/place/Mumbai), Maharashtra                |     |

Recruitment and acquisition centres
===================================

System software has been installed on the c-VEDA server as described in file **`/cveda/databank/framework/INSTALL.txt`**.

Application software has been deployed on the c-VEDA server under **`/cveda/databank/framework/cveda_databank`**:
```shell
cd /cveda/databank/framework
git clone https://github.com/cveda/cveda_databank.git
```
Databank operations, based on the above application software, are described in specific pages:
* [[Pseudonymization]]: generate _PSC1_ and _PSC2_ codes,
* [[Psytools]]: download and anonymize Psytools questionnaires from Delosis servers.