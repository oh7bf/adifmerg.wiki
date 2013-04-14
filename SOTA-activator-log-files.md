The SOTA activation log files are usually typed directly into the [database](http://www.sotadata.org.uk/). It could be useful to keep a copy of the activation log on the local disk. The database allows saving of the log as a comma separated value QSO list. 

If the activation log from certain date needs to be uploaded to [LoTW](http://www.arrl.org/logbook-of-the-world) too, the QSOs from that date can be used to create an ADIF-file with **qsorep** command **create**. For example for an activation that took place on March 31 2013 from summit _SOTAREF_ with station call sign MY0CALL the ADIF-log file 20130331SOTAREF.adi is created

`20130331SOTAREF create log /home/my0call/Downloads/mylog.csv sotaMY0CALL -S QSO_DATE=20130331`

The filter _sotaMy0CALL_ could be a line like

`| adifmerg -f - -o -R MY_SOTA=SOTA -A MY_COUNTRY=Finland,MY_ITU_ZONE=18,MY_CQ_ZONE=15`

The log file 20130331SOTAREF.adi is then exported for signing and uploading to LoTW

`20130331SOTAREF export lotw`

Now the new file lotw/20130331SOTAREF_lotw.adi can be signed with the **tqsl** program and uploaded to LoTW.