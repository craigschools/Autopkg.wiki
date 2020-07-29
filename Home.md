**Documentation for my learning process on how to create Autopkg recipes:**

***

Modify [Autopkg Recipe Tempalte](https://github.com/craigschools/Autopkg/blob/master/Autopkg%20Recipe%20Template) replacing APPLICATION with the name of the application the recipe is for.

Get the parent recipe name by running "autopkg info EXAMPLE.pkg" in Terminal replacing "EXAMPLE" with the name of the application and possibly pkg with dmg.

Save the recipe in GITHUB

Update Repos in Autopkgr

Right click the new recipe in Autopkgr and select create override. Append "CCSD_" prefix to override unique name.

Right click on override in Autopkgr and select Update trust for override.

Check the box next to the override. The recipe should now run successfully.