We use [Psytools](https://www.delosis.com/) questionnaires to collect demographics, clinical and environmental data:

|    | Acronym         | Instrument name |
|----|-----------------|-----------------|
|  1 | TS              | Testing Situation |
|  2 | SDIM            | Socio-demographic Information and Migration questions |
|  3 | EEQ             | Environmental Exposures Questionnaire |
|  4 | APQ_CHILD       | [Alabama Parenting Questionnaire](http://fs.uno.edu/pfrick/APQ.html) - Child form |
|  5 | ACEIQ           | [Adverse Childhood Experiences - International Questionnaire](http://www.who.int/violence_injury_prevention/violence/activities/adverse_childhood_experiences/en/) |
|  6 | SCQ             | School Climate Questionnaire |
|  7 | SFQR            | Short Food Questionnaire - Revised |
|  8 | MINI5KID        | Mini International Neuropsychiatric Interview - KID version |
|  9 | ASSIST          | [Alcohol, Smoking, and Substance Involvement Screening Test](http://www.who.int/substance_abuse/activities/assist/en/) |
| 10 | FHQ             | Family History Questionnaire |
| 11 | MPQ             | Medical Problems Questionnaire |
| 12 | PDS             | [Physical/Pubertal Developmental Scale](https://dx.doi.org/10.1007/BF01537962) |
| 13 | DS              | Digit Span |
| 14 | CORSI           | [Corsi block tapping test](http://digitool.library.mcgill.ca/R/?func=dbin-jump-full&object_id=93903) |
| 15 | KIRBY           | [Now-or-later test](https://www.ncbi.nlm.nih.gov/pubmed/10100392) |
| 16 | TMT             | Trail Making Test |
| 17 | WCST            | Wisconsin Card Sorting Test |
| 18 | SST             | Stop Signal Task |
| 19 | BART            | [Balloon Analogue Risk Task](https://www.ncbi.nlm.nih.gov/pubmed/12075692) |
| 20 | ERT             | [Emotion Recognition Task](https://dx.doi.org/10.2466/PMS.104.2.589-598) |
| 21 | SOCRATIS        | [Social Cognition RAting Tools in Indian Setting](https://doi.org/10.1016/j.ajp.2011.05.014) |
| 22 | ANTHROPOMETRY   | Anthropometry |
| 23 | PHIR            | Pregnancy History Interview - Revised |
| 24 | IFVCS           | [Indian Family Violence and Control Scale](https://doi.org/10.1371/journal.pone.0148120) |
| 25 | CBQ_PARENT      | Childhood Behaviour Questionnaire |
| 26 | APQ_PARENT      | [Alabama Parenting Questionnaire](http://fs.uno.edu/pfrick/APQ.html)  - Parent form |
| 27 | SDQ_PARENT      | Strengths and Difficulties Questionnaire - Parent version |
| 28 | SDQ_CHILD       | Strengths and Difficulties Questionnaire - Child version |
| 29 | _SDQ Adult ?_   | Strengths and Difficulties Questionnaire - Adult version |
| 30 | DEBRIEF         | Debrief proforma |
| 31 | AAQ             | [Adolescent Attachment Questionnaire](https://doi.org/10.1023/A:1022891225542) |
| 32 | SCAMP_SELF      | [Study of Cognition, Adolescents and Mobile Phones](http://www.scampstudy.org) - self report questionnaire |
| 33 | SCAMP_PARENT    | [Study of Cognition, Adolescents and Mobile Phones](http://www.scampstudy.org) - parent questionnaire |
| 34 | EATQr           | [Early Adolescent Temperament Questionnaire](https://doi.org/10.1177/0272431692012002002) - [Revised](https://research.bowdoin.edu/rothbart-temperament-questionnaires/instrument-descriptions/the-early-adolescent-temperament-questionnaire/) |
| 35 | PBI             | [Parental Bonding Instrument](https://doi.org/10.1111/j.2044-8341.1979.tb02487.x) |
| 36 |                 | [Adult Temperament Questionnaire](https://doi.org/10.1016/j.jrp.2006.11.002) |
| 37 | BIG5            | Big Five Personality Test |
| 38 | MINI5           | [Mini International Neuropsychiatric Interview](https://doi.org/10.1016/S0924-9338(97)83296-8) - version 5 |

Tasks may differ in each age band:

| Age band ID | Age range | # Psytools tasks |
|:-----------:|----------:|-----------------:|
|      C1     |      6-11 |               29 |
|      C2     |     12-17 |               33 |
|      C3     |     18-23 |               33 |

Details can be found in the _Recruitment and Assessment Administration Manual_ of the c-VEDA project.  Here we merely describe how questionnaires are downloaded from the [Delosis server](https://psytools.delosis.com/sma/) as CSV files, then anonymized and further pseudonymized.

## Download questionnaires

Store identifiers for the Delosis server in the [**`~/.netrc`**](https://www.gnu.org/software/inetutils/manual/html_node/The-_002enetrc-file.html) file of the service account on the c-VEDA server.

Install Ubuntu package [*moreutils*](https://joeyh.name/code/moreutils/) which provides command *`ts`* and create a specific directory for log files:
```shell
sudo apt-get install moreutils
sudo mkdir /var/log/databank
sudo chown databank:databank /var/log/databank
```

Finally set a crontab on the c-VEDA server to schedule daily downloads from the Delosis server, at 6 AM IST, using Python script [`cveda_databank/psytools/cveda_psytools_download.py`](https://github.com/cveda/cveda_databank/blob/master/psytools/cveda_psytools_download.py) and wrapper shell script [`cveda_databank/psytools/cveda_psytools_all.sh`](https://github.com/cveda/cveda_databank/blob/master/psytools/cveda_psytools_all.sh):
```shell
sudo crontab -u databank - <<EOF
0 6 * * * /cveda/databank/framework/cveda_databank/psytools/cveda_psytools_all.sh
EOF
```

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

Initially, the authoritative sources for the date of birth used to be Psytools questions `ACEIQ_C2` and `PHIR_01`. Unfortunately there were discrepancies and no way to decide. An additional Excel file is now provided (_`PSC1_DOB_2017-01-21.xlsx`_ as of this writing) that contains results from further investigations.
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

## Codebook, format and units

There is no codebook yet. Field `Trial result` in CSV files exported from Psytools includes:
* dates (format is `dd-mm-yyyy`),
* measures of length (formatting rules are currently quite loose and include `12.3 inch`, `12.3INCH`, `12.3CM`, `12.3 cms`, `12.3` which would require extensive curation to extract useful information),
* integers,
* floats,
* a choice of `F` and `M` for gender
* ...

This needs to be improved as questionnaires mature.