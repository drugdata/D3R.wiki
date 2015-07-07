This page describes the deployment process for D3R onto nif1.

# Testing

Before deploy verify code is working by invoking:

```Bash
 make test-all
````
All tests should pass

# Committing code and tagging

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

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (WARNING: don't do this if you have already deployed the app)


# Updating bamboo plan

1) Under D3R project click on the **D3R Prod Deploy** plan.  
2) Click on the **Actions** link and select **Configure plan** 
3) 

# Running bamboo plan