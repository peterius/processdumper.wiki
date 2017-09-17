### Things it does
+ processdumper -p [process id] -nd
    dumps some api calls to USER documents "processdumper" directory with the name [pid].log or
    to another specified log file
+ processdumper -p [process id] -n
    dumps images from memory for a process, exe, libs, etc.., _somewhat untested_
+ processdumper -r [output directory]     _probably just for DEBUGging, will remove_;  
    tries to reconstitute half completed dump process

### Things that might be nice
+ a separate GUI thread to view calls without writing anything to file, faster, maybe with an option to save to file;
    the problem is this requires starting another thread which either could be killed or has to be finagled
+ do something more interesting with a system driver, for instance:
+ verify IDT hooks
+ checksum pieces of the kernel for comparison database
+ post and pre-hooks should alter data and return values
+ special hooks for hiding processdumper in memory, GetProcAddress, etc..  