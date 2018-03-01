This file is downloaded in [stage.2.dataimport][stage.2.dataimport] from box server and is a text file comma separated variable (CSV) format containing contact information about the contestants. It is used to map guid's to emails so they get results from evaluation.

Structure is as follows:

Old version:

```Bash
name,d3rusername,guid,email
```

New version:

```Bash
name,d3rusername,guid,email,priority
```

Example:

```Bash
name,d3rusername,guid,email,priority
bob smith,bsmith,12345,bob@smith.com,10
```

