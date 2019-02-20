# Introduction
Assume you have one **master** branch where your current development is done.
You also have an older branch, e.g. version **1.04**.

Now you want to change some code in **both** branches.

And you do not know so much about iceberg/git. 
This step by step doc should help you.

# local branches
First, open the repository manager

![open repository manager](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-repomanager.png)

Be sure that you have both branches local

![branches](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-branches.png)

You checkout branch 1.04 by right click on it and selecting checkout. This loads the code of the branch 1.04 into your image.

![checkout104](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-checkout104.png)


# create branch for fix
From this, you create a branch for your fix by click on branch in the repository manager

![create branch](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-createbranch.png)

You see that you now have the myFirstHotfix branch as current branch in the lower left corner of the repositories window (myFirstHotfix at 5186269)

![repository with hotfix ](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-repository.png)

Everything you do now will be committed into this branch.

# commit your fix in the fix branch
Now fix the bug/change the code.

And commit it into the myFirstHotfix branch

![commit](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-commit%20bugfix.png)

Now you have one more branch in the repositories branches list.

![3 branches now](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-3branches.png)

myFirstHotfix is written in bold because this is the current branch. 

# commit in 1.04
Switch to branch 1.04 by selecting it and choose "Checkout branch"

The preview shows the changes which will be done from myFirstHotfix into the 1.04 branch. The working copy is the myFirstHotfix branch. You press checkout and you're changes are applied into 1.04. 

![preview 1.04](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-preview104.png)

Now, 1.04 in bold because this is the current branch. 

# commit in master
You are not finished because you want to apply this changes also in master. For this, change the repository to master so that is appears in bold in the repository.








 