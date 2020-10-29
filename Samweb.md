# uBooNE gpvms

kx509

samweb 

samweb list-definition-files prod_extbnb_swizzle_optfilter_crt_inclusive_v6_G1

samweb prestage-dataset --defname=prod_extbnb_swizzle_optfilter_crt_inclusive_v6_G1

**why prestage?**
Files NOT located in /pnfs/uboone/persistent or /pnfs/uboone/scratch are in areas that are taped-backed storage, Enstore. And while the files are permanently stored on tape, in order to access those files, they must be staged to disk within dCache in order to be processed. For a file to be staged to tape, the system must wait for a tape drive to become available and for the file to be located on that tape. This process can take from minutes up to many hours (20+ hours depending on Enstore load) This means that in order to process a file, you are strongly encouraged to stage the file well ahead of time so that reading of the file will be prompt and not cause delay. (Trying to interactively read a file while that is not staged from tape will cause the interactive session to hang waiting for access. Again, this can be hours.) In order to prestage a dataset you should issues the following commands:

**Possible errors**
HTTP error: 502 Bad Gateway: retrying in 1 s
HTTP error: 500 Internal Server Error: retrying in 8 s


# DUNE gpvms