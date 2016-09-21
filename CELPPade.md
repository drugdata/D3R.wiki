CELPPade is a set of scripts and a python framework to make it easier to participate in the CELPP challenge. More specifically CELPPade provides a tool to download challenge data, a set of template python code that participants can use to implement docking, and finally a tool to upload the docked results to CELPP. 

## WARNING THIS DOCUMENTATION IS NOT COMPLETE AND MORE THEN LIKELY CONTAINS ERRORS

### Quick start

```Bash

# D3R aka celpp will be on pypi in the next few weeks
pip install d3r

# write ftp configuration
echo "host dav.box.com" > ~/celppftp.config
echo "user <box.com USERNAME>" >> ~/celppftp.config
echo "pass <box.com PASSWORD>" >> ~/celppftp.config
echo "path /dav/celppweekly" >> ~/celppftp.config
echo "challengepath /dav/celppweekly/challengedata" >> ~/celppftp.config
echo "submissionpath /dav/celppweekly/usersubmissions" >> ~/celppftp.config
echo "contestantid 12345" >> ~/celppftp.config

# downloads the challenge data
getchallengedata.py -f ~/celppftp.config -u ~/challenge

# run dock under ~/challenge/dock

# uploads the docked results
packdockingresults.py -f ~/celppftp.config -d ~/challenge/dock
```