# Introduction
Assume you have one **master** branch where your current development is done.
You also have an older branch, in this example it is version **1.04**.

You want to change some code in **both** branches. This could happen, if you have to make a hotfix. 

If you do not know so much about iceberg/git, this step by step doc should help you.

# local branches
First, open the repository manager

![open repository manager](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-repomanager.png)

Be sure that you have both branches local

![branches](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-branches.png)

You checkout branch 1.04 by right click on it and selecting checkout. This loads the code of the branch 1.04 into your image.

![checkout104](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-checkout104.png)


# create branch for fix
From this, you create a branch for your fix by click on branch in the repository manager. This means that the base code for this fix is the code of the version 1.04.

![create branch](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-createbranch.png)

You see that you now have the myFirstHotfix branch as current branch in the lower left corner of the repositories window (myFirstHotfix at 5186269). In this moment you can see the code loaded currently as some kind of copy of 1.04.

![repository with hotfix ](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-repository.png)

Everything you do now will be committed into this branch "myFirstHotfix".

# commit your fix in the fix branch
Now fix the bug/change the code.

And commit it into the myFirstHotfix branch by selecting the commit button in the working copy of ...

![commit](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-commit%20bugfix.png)

Now you have one more branch in the repositories branches list.
Your new code is only in the myFirstHotfix branch. The next steps will add the code to 1.04 and to master.

![3 branches now](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-3branches.png)

myFirstHotfix is written in bold because this is the current branch. 

# commit in 1.04
Switch to branch 1.04 by selecting it and choose "Checkout branch"

The Preview of checkout window tells you that when you load the code of version 1.04, the new method is no longer there because it is only in the current working copy you are about to leave.

![preview 1.04](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-preview104.png)

Now, 1.04 in bold because this is the current branch. 

In the repository manager, select "Merge". In the dialog, you see the current branch (1.04) and you select the branch where you want get the new code from, this is myFirstHotfix.

![merge local 104](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-merge%20hotfix%20into%20104.png)

You see the preview of the merge. press Press "Merge".

 ![preview of merge 104](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-preview%20of%20merge%20104%20.png)

This creates a merge of the myFirstHotfix code into the current 1.04 working copy.

# commit in master
You are not finished because you want to apply this changes also in master. For this, change the repository to master so that is appears in bold in the repository (checkout branch). If this branch is much newer than the branch from where you started your hotfix (in this example, 1.04) then you see a lot of code here. It shows all the code which is not in the hotfix (because this started in the old version) but in the target. 

![preview master](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-preview%20master.png)

press checkout.

merge

 ![merge master ](https://github.com/SabineMa/iceberg/blob/master/docs/images/hotfix-preview%20merge%20master.png)

Until now, everything is done local.

Now you have 2 commits to push if you want








 