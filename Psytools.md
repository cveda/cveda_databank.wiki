We use [Psytools](https://www.delosis.com/) questionnaires to collect demographics, clinical and environmental data.

Here we merely describe how questionnaires are downloaded from the [Delosis server](https://psytools.delosis.com/sma/) as CSV files, then anonymized and further pseudonymized.

## Download questionnaires

Store identifiers for the Delosis server in the [**`~/.netrc`**](https://www.gnu.org/software/inetutils/manual/html_node/The-_002enetrc-file.html) file of the service account on the c-VEDA server.

Install Ubuntu package [***moreutils***](https://joeyh.name/code/moreutils/) which provides ***`ts`*** and create a specific directory for log files:
```shell
sudo apt-get install moreutils
sudo mkdir -p /var/log/databank/psytools
sudo chown -R databank:databank /var/log/databank
```

Finally set a crontab on the c-VEDA server to schedule daily downloads from the Delosis server, at 6 AM IST, using Python script [`cveda_databank/psytools/cveda_psytools_download.py`](https://github.com/cveda/cveda_databank/blob/master/psytools/cveda_psytools_download.py), and `ts` to add nice timestamps to logs:
```shell
sudo crontab -u databank - <<EOF
0 6 * * * /cveda/databank/framework/cveda_databank/psytools/cveda_psytools_download.py 2>&1 | ts '\%Y-\%m-\%d \%H:\%M:\%S \%Z LOG:' >> /var/log/databank/psytools/download.log
EOF
```

## Anonymize and pseudonymize questionnaires

The goal is to further de-identify questionnaires by:
 1. substituting subject age in days for questionnaire dates,
 2. removing columns with possibly sensitive information (date of birth) or useless information (`id_check_gender`, `ID_check_gender`, `id_check_dob`, `ID_check_dob` should only be used for error checking with PSC1 codes and not used with PSC2).


## Codebook, format and units

There is no codebook yet. Field `Trial result` in CSV files exported from Psytools includes:
* dates (format is `dd-mm-yyyy`),
* measures of length (formatting rules are quite loose and include `12.3 inch`, `12.3INCH`, `12.3CM`, `12.3 cms`, `12.3` which requires extensive curation to extract useful information),
* integers,
* floats,
* a choice of `F` and `M` for gender
* ...

This needs to be improved as questionnaires mature.