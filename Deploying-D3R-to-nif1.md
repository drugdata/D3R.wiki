This page describes the deployment process for D3R onto nif1.

**NOTE: THESE INSTRUCTIONS ARE FOR DOING A RELEASE ONLY AND NOT FOR REGULAR COMMITS**


# Testing

Before deploy verify code is working by invoking:

```Bash
make coverage
```
The above command runs the unit tests and calculates code coverage of the unit tests.  

```Bash
 make test-all
````
All tests should pass

```Bash
make lint
```
Lint should not complain

# Committing code and tagging for RELEASE

Before doing a release, the code must be assigned a new version, committed to github, and tagged in the github repo.  

First run **git tag** to find the latest version.  Pick the next highest version number.  The tags in github start with **v** because versions cannot start with numeric value.  

**git tag example:**

```Bash
$ git tag
v0.2.0
v0.3.0
v0.4.0
```

Now update the following two files with a new version.  Omit the **v** when setting the version

In **d3r/__init__.py** set the version in **__version__** field

In **setup.py** update the version in **version=''** field

Commit the above changes and push to **master**:

```Bash
git commit -m 'message...' d3r/__init__.py setup.py
git push origin master
```

Now tag source with version:

```Bash
git tag -a v0.4.0 -m 'Information describing release'
```

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v0.4.0
```

The tag should be visible from github now.  If not something is wrong.


# Updating bamboo plan

1. Under D3R project click on the **D3R Prod Deploy** plan.  
1. Click on the **Actions** link and select **Configure plan** 
1. Click on **Source repositories** tab and click on **Git** link just above **Add repository** button
1. Adjust **Branch** field to new tag committed and click **Save repository** button

# Running bamboo plan

1. Click **Run** button in the upper right corner of screen and select **Run plan**
1. If all goes well the plan will succeed and the new version will be deployed to nif1. 
1. To verify deploy log onto nif1 and run **celpprunner.py --version** The version number should match the tag minus the **v**