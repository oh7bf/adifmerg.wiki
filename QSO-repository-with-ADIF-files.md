The **qsorep** can be used to create and maintain a directory for a ADIF-log file repository. The ADIF-log files in the repository can be updated, edited and used to produce log files in other formats like Cabrillo, comma separated values or simple ASCII file text logs. Two ADIF-logs can be merged to one ADIF-log file. The **qsorep** uses the **adifmerg** as a log file filter to do the necessary modifications to the log files. Each ADIF-log file in the repository has a configuration file that defines the filters for different operations. New filters can be added to the _filter_ directory in the repository. For example the filter to produce an ADIF-file from a typical Cabrillo log could be a single line in the filter file _cbr2adif_

`| adifmerg -f -cbr -o` 

The output from the opened Cabrillo log file is then piped through this filter to produce an ADIF-file.
