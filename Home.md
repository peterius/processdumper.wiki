# **processdumper Wiki**
_Last Updated 170917_

### Things it does
+ processdumper -p [process id] -nd
    dumps some api calls to USER documents "processdumper" directory with the name [pid].log or
    to another specified log file

### Things that might be nice
+ a separate GUI thread to view calls without writing anything to file, maybe with an option to save to file
    the problem is this requires starting another thread which either could be killed or has to be finagled
+ do something more interesting with a system driver, for instance:
+ verify IDT hooks
+ checksum pieces of the kernel for comparison database