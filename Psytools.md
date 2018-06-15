We use [Psytools](https://www.delosis.com/) questionnaires to collect demographics, clinical and environmental data:

| Psytools        | Acronym         | Instrument name |
|:----------------|:----------------|:----------------|
| TS              |                 | Testing Situation |
| SDIM            |                 | Socio-demographic Information and Migration questions |
| EEQ             |                 | Environmental Exposures Questionnaire |
| APQ_CHILD       | APQ             | [Alabama Parenting Questionnaire](http://fs.uno.edu/pfrick/APQ.html) - Child form |
| ACEIQ           | ACE-IQ          | [Adverse Childhood Experiences - International Questionnaire](http://www.who.int/violence_injury_prevention/violence/activities/adverse_childhood_experiences/en/) |
| SCQ             |                 | School Climate Questionnaire |
| SFQR            |                 | Short Food Questionnaire - Revised |
| MINI5KID        | MINI-KID        | [Mini International Neuropsychiatric Interview for Children and Adolescents](https://doi.org/10.4088/JCP.09m05305whi) |
| ASSIST          |                 | [Alcohol, Smoking, and Substance Involvement Screening Test](http://www.who.int/substance_abuse/activities/assist/en/) |
| FHQ             |                 | Family History Questionnaire |
| MPQ             |                 | Medical Problems Questionnaire |
| PDS             |                 | [Pubertal Development Scale](https://dx.doi.org/10.1007/BF01537962) |
| DS              |                 | Digit Span ([PEBL](https://dx.doi.org/10.1016%2Fj.jneumeth.2013.10.024)) |
| CORSI           |                 | [Corsi block tapping test](http://digitool.library.mcgill.ca/R/?func=dbin-jump-full&object_id=93903) ([PEBL](https://dx.doi.org/10.1016%2Fj.jneumeth.2013.10.024)) |
| KIRBY           |                 | [Now-or-later test](https://www.ncbi.nlm.nih.gov/pubmed/10100392) ([PEBL](https://dx.doi.org/10.1016%2Fj.jneumeth.2013.10.024)) |
| TMT             |                 | Trail Making Test ([PEBL](https://dx.doi.org/10.1016%2Fj.jneumeth.2013.10.024)) |
| WCST            |                 | Wisconsin Card Sorting Test ([PEBL](https://dx.doi.org/10.1016%2Fj.jneumeth.2013.10.024)) |
| SST             |                 | [Stop Signal Task](http://dx.doi.org/10.1037/0033-295X.91.3.295) |
| BART            |                 | [Balloon Analogue Risk Task](https://www.ncbi.nlm.nih.gov/pubmed/12075692) |
| ERT             |                 | [Emotion Recognition Task](https://dx.doi.org/10.2466/PMS.104.2.589-598) |
| SOCRATIS        |                 | [Social Cognition RAting Tools in Indian Setting](https://doi.org/10.1016/j.ajp.2011.05.014) |
| ANTHROPOMETRY   |                 | Anthropometry |
| PHIR            |                 | Pregnancy History Interview - Revised |
| IFVCS           |                 | [Indian Family Violence and Control Scale](https://doi.org/10.1371/journal.pone.0148120) |
| CBQ_PARENT      |                 | Childhood Behaviour Questionnaire |
| APQ_PARENT      | APQ             | [Alabama Parenting Questionnaire](http://fs.uno.edu/pfrick/APQ.html)  - Parent form |
| SDQ_PARENT      | SDQ             | [Strengths and Difficulties Questionnaire](https://doi.org/10.1111/j.1469-7610.1997.tb01545.x) - Parent version |
| SDQ_CHILD       | SDQ             | [Strengths and Difficulties Questionnaire](https://www.ncbi.nlm.nih.gov/pubmed/9826298) - Child version |
| SDQ_ADULT       | SDQ             | Strengths and Difficulties Questionnaire - Adult version |
| DEBRIEF         |                 | Debrief proforma |
| AAQ             |                 | [Adolescent Attachment Questionnaire](https://doi.org/10.1023/A:1022891225542) |
| SCAMP_SELF      | SCAMP           | [Study of Cognition, Adolescents and Mobile Phones](http://www.scampstudy.org) - self report questionnaire |
| SCAMP_PARENT    | SCAMP           | [Study of Cognition, Adolescents and Mobile Phones](http://www.scampstudy.org) - parent questionnaire |
| EATQr           |                 | [Early Adolescent Temperament Questionnaire](https://doi.org/10.1177/0272431692012002002) - [Revised](https://research.bowdoin.edu/rothbart-temperament-questionnaires/instrument-descriptions/the-early-adolescent-temperament-questionnaire/) |
| PBI             |                 | [Parental Bonding Instrument](https://doi.org/10.1111/j.2044-8341.1979.tb02487.x) |
| ATQ             |                 | [Adult Temperament Questionnaire](https://doi.org/10.1016/j.jrp.2006.11.002) |
| BIG5            |                 | Big Five Personality Test |
| MINI5           | MINI            | [Mini International Neuropsychiatric Interview](https://www.ncbi.nlm.nih.gov/pubmed/9881538) - version 5 |

Tasks may differ in each age band:

| Age band ID | Age range | # Psytools tasks |
|:-----------:|----------:|-----------------:|
|      C1     |      6-11 |               29 |
|      C2     |     12-17 |               33 |
|      C3     |     18-23 |               33 |

Details can be found in the _Recruitment and Assessment Administration Manual_ of the c-VEDA project.  Here we merely describe how questionnaires are downloaded from the [Delosis server](https://psytools.delosis.com/sma/) as CSV files, then anonymized and further pseudonymized.

## Date of birth

We rely on the date of birth (DOB) to further anonymize questionnaires, by changing the date of all events related to a subject (be it a child or a parent) into an age in days at the event. For that we subtract the date of the event to the date of birth. Here is an example of typical Python code:
```
from datetime import datetime
from cveda_databank import DOB_FROM_PSC1

psc1 = '110001234567'

date_of_birth = DOB_FROM_PSC1[psc1]

timestamp_of_event = datetime.strptime(event, '%Y-%m-%d %H:%M:%S.%f')
date_of_event = timestamp_of_event.date()
age_in_days = date_of_event - date_of_birth
```

Initially, the authoritative sources for the date of birth used to be Psytools questions `ACEIQ_C2` and `PHIR_01`. Unfortunately there were discrepancies and no way to decide. Additional Excel recruitment files are now provided (_`recruitment_file_PGIMER_04-06-2018.xlsx`_ for example) that contains results from further investigations.
This will probably be the authoritative source for date of birth. Because new discrepancies were in
turn detected in the Excel file itself, I have written a script
[mri/cveda_mri_collect.py](https://github.com/cveda/cveda_databank/blob/master/mri/cveda_mri_collect.py)
to report discrepancies so that acquisition centres can update the Excel file if possible — the Psytools
questionnaires will unfortunately not be updated.

## De-identification

The goal is to further de-identify Psytools questionnaires using further pseudonymization and anonymization techniques:
 1. PSC1 codes are converted to PSC2 codes in field `User code`.
 2. We remove cross-checking questions without scientific purpose from all Psytools questionnaires. Specifically questions `id_check_gender`, `ID_check_gender`, `id_check_dob`, `ID_check_dob` should only be used for error checking with PSC1 codes and not used with PSC2).
 3. We substitute age of subject in days for dates, as described above:
    * in time stamps `Completed Timestamp` and `Processed Timestamp` for all questions,
    * in field `Trial result` of questions `ACEIQ_C3`, `PDS_07a`, `PHIR_01` and `PHIR_02`.
 4. In the future we may remove or sanitize other questions, if they contain other sensitive information such as names.

## Processing

Store identifiers for the Delosis server in the [**`~/.netrc`**](https://www.gnu.org/software/inetutils/manual/html_node/The-_002enetrc-file.html) file of the service account on the c-VEDA server.

Install Ubuntu package [*moreutils*](https://joeyh.name/code/moreutils/) which provides command *`ts`* and create a specific directory for log files:
```shell
sudo apt-get install moreutils
sudo mkdir /var/log/databank
sudo chown databank:databank /var/log/databank
```

Finally set a crontab on the c-VEDA server to schedule daily processing:
```shell
sudo crontab -u databank - <<EOF
10 4 * * * /cveda/databank/framework/cveda_databank/psytools/cveda_psytools_download.py 2>&1 | ts '\%Y-\%m-\%d \%H:\%M:\%S \%Z' >> /var/log/databank/cveda_psytools_download.log
15 4 * * * /cveda/databank/framework/cveda_databank/psytools/cveda_psytools_deidentify.py 2>&1 | ts '\%Y-\%m-\%d \%H:\%M:\%S \%Z' >> /var/log/databank/cveda_psytools_deidentify.log
20 4 * * * /cveda/databank/framework/cveda_r/R/cveda_psytools_derive.R 2>&1 | ts '\%Y-\%m-\%d \%H:\%M:\%S \%Z' >> /var/log/databank/cveda_psytools_derive.log
EOF
```
* The Python script [`cveda_databank/psytools/cveda_psytools_download.py`](https://github.com/cveda/cveda_databank/blob/master/psytools/cveda_psytools_download.py) exports Psytools data from the Delosis server into CSV files.
* The Python script [`cveda_databank/psytools/cveda_psytools_deidentify.py`](https://github.com/cveda/cveda_databank/blob/master/psytools/cveda_psytools_deidentify.py) further de-identifies Psytools data.
* The R script [`cveda_r/R/cveda_psytools_derive.R`](https://github.com/cveda/cveda_databank/blob/master/R/cveda_psytools_derive.R) derives Psytools data and converts from long to wide format.

## Codebook, format and units

There is no codebook yet. Field `Trial result` in CSV files exported from Psytools includes:
* dates (format is `dd-mm-yyyy`),
* measures of length (formatting rules are currently quite loose and include `12.3 inch`, `12.3INCH`, `12.3CM`, `12.3 cms`, `12.3` which would require extensive curation to extract useful information),
* integers,
* floats,
* a choice of `F` and `M` for gender
* ...

This needs to be improved as questionnaires mature.