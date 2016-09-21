[pdbdef]: http://www.rcsb.org/pdb/static.do?p=file_formats/pdb/index.html
[pdb]: http://www.rcsb.org/pdb/home/home.do
[celppchallenge]: https://ucsd-cddi.box.com/v/celppchallenge
[box]: https://www.box.com/home
[drugdesign]: https://drugdesigndata.org/
[drugdesignregister]: https://drugdesigndata.org/join
[webdav]: https://community.box.com/t5/Managing-Your-Content/Does-Box-support-WebDAV/ta-p/310

![challenge data celpp week](images/challenge_data_celpp_week.png)

## Challenge start

Each week by early Sunday PDT, [CELPP](CELPP) will provide (via flat compressed file) a set of **Candidate** [PDBs][pdbdef] and **Ligands** to be docked by participants. This flat file will be uploaded to [Box][celppchallenge] which will be accessible via [web][box] or [WebDav][webdav] (with [Box][box] account and sharing setup by D3R)
    
## Users download challenge

When the [Challenge data package](Challenge-data-file-structure) becomes available on [Box][celppchallenge], [CELPP](CELPP) will create a **latest.txt** file in [Box][celppchallenge] directory.  The contents of **latest.txt** denotes the name of [Challenge data package](Challenge-data-file-structure).  The existance of **latest.txt** can tell the user they can download the data which follows this [structure](Challenge-data-file-structure).

To perform the above step please look at [CELPPade](CELPPade) which is a set of tools and framework to make participating in the challenge easier.

## Users perform docking

Users should then perform docking and organize the results in the format specified [here](Challenge-docked-results-file-structure).

To perform the above step please look at [CELPPade](CELPPade) which is a set of tools and framework to make participating in the challenge easier.

## Users upload results

Before Tuesday afternoon 3pm PDT, users need to upload the results file from previous step to the directory on [Box][box] denoted by D3R staff response email.  

To perform the above step please look at [CELPPade](CELPPade) which is a set of tools and framework to make participating in the challenge easier.

## Challenge finish

[CELPP](CELPP) will automatically score the dockings and disseminate the results back to the Users via email and in the future via web.  
