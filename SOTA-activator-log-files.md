SOTA activation paper logs are usually typed directly into the [database](http://www.sotadata.org.uk/). Sometimes it is useful to keep a copy of the activation log on local computer disk. The database allows saving the log as a comma separated value (CSV) QSO list. 

`adifmerg` can convert the CSV-file to ADIF using header line that defines columns in the CSV-file. If header is missing it needs to be added. Typically the header line looks like following.

```csv
X,Call (my call),Full Reference (my summit),Date,Time,Band,Mode,Call (his call),Full Reference (his summit),Comments
```

The conversion hash `%cconv` can be edited for custom columns.

```perl
# csv record convertion hash
my %cconv = ("Band" => "BAND",
             "Full reference" => "SOTA_REF",
             "Station worked" => "CALL",
...);
```

If the activation log from certain date needs to be uploaded to [LoTW](http://www.arrl.org/logbook-of-the-world) too, the QSOs from that date can be used to create an ADIF-file with `qsorep` command **create**. For example for an activation that took place on March 31 2013 from summit _SOTAREF_ with station call sign MY0CALL the ADIF-log file `20130331SOTAREF.adi` is created

```bash
qsorep -l QsoRepository/
log: 20130331SOTAREF create log /home/my0call/Downloads/mylog.csv sotaMY0CALL -S QSO_DATE=20130331
```


The filter file `sotaMY0CALL`, located in `QsoRepository/filter`, could be a line like

`| adifmerg -f - -o -R MY_SOTA=SOTA -A MY_COUNTRY=Finland,MY_ITU_ZONE=18,MY_CQ_ZONE=15`

After the log file has been created it is useful to check how it looks like with command

`20130331SOTAREF list verbosed`

If any corrections are needed or more data needs to be added like activation grid square, county, rig or used power, the file can be edited with

`20130331SOTAREF edit diff`  

The log file `20130331SOTAREF.adi` is then exported for signing and uploading to LoTW

`20130331SOTAREF export lotw`

Now the new file `lotw/20130331SOTAREF_lotw.adi` can be signed with the **TQSL** program and uploaded to LoTW. The station location information with grid square locator and county are given again in the **TQSL** program as part of electronic log signing procedure.