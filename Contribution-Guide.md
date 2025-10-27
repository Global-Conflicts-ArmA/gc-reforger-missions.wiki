# Description

This covers using GitHub and its desktop app to contribute missions to GC.

## Setup

First of all, you will need to sign in to GitHub or create an account if you don't have one already.

Also visit https://desktop.github.com/download/ to download GitHub desktop, and run the installer.

![Screenshot 2025-01-12 091358](https://github.com/user-attachments/assets/499ebacb-2df2-4461-8e13-954b9e865d17)
Once installed, click Sign in to GitHub.com and use the same account you created earlier to authenticate your GitHub desktop app with your GitHub account.

## Branching from gc-reforger-missions

While logged in to GitHub, visit https://github.com/Global-Conflicts-ArmA/gc-reforger-missions and click "x Branches" then click [New Branch](https://github.com/Global-Conflicts-ArmA/gc-reforger-missions/branches) at the top right.

![Screenshot 2025-01-12 092627](https://github.com/user-attachments/assets/54eaa11c-0c79-426c-baf5-b08cd25358c4)

On the "Create a branch" popup, make sure the "Source" is set to "master", enter your new branch name (choose something that makes sense, like the name of the mission you're about to work on), then click "Create new branch".

## Downloading your repo and adding it to the workbench

In the GitHub desktop app, click Clone a repository from the internet, then choose gc-reforger-missions in the list.

![Screenshot 2025-01-12 092814](https://github.com/user-attachments/assets/7f0b4227-eeda-4c8f-96cd-f1c8722da56b)
![Screenshot 2025-01-12 092820](https://github.com/user-attachments/assets/f4e3946b-02da-4711-a8c3-aa726f98d04d)

Choose that you want to contribute to the parent project.

![Screenshot 2025-01-12 092930](https://github.com/user-attachments/assets/4c9c35f9-b73e-4be2-94e5-8bfdf50dc452)

You have now downloaded the repository. To find where this is on your machine, click Repository -> Show in Explorer to open the folder in your windows explorer. Make sure it not not in a OneDrive folder.

Next, open the Arma Reforger Tools.

![Screenshot 2025-01-12 093137](https://github.com/user-attachments/assets/667416bf-f641-4c33-8453-85537a7570d6)

In the bottom left, click Add Project -> Add Existing Project. Now navigate to the repository we cloned a moment ago, and double-click the addon.gproj file. Once that's done, you should see Global Conflicts Missions in the list, and you can work in the Workbench on the addon like normal from here. Structure and content guidelines can be found [here](https://github.com/Global-Conflicts-ArmA/gc-reforger-missions/wiki/Mission-guidelines).

## Committing

Once you've worked on your mission and it is ready for submission, open GitHub desktop. You should see a list of changes shown on the left side of the window. In the bottom left, enter your mission name (i.e. COOP (12-24) Example by arc) and commit to your branch.

The commit now exists on your local git. To push it to your GitHub repository, simply click Push Origin at the top of your screen.

## Opening a pull request

In the GitHub website, visit the missions repository. You should see that your branch is 1 commit ahead of the master branch. Under this notification, click contribute -> Open pull request.

Add a title with your mission name, and put any information that we need to know in the description to review your mission. Click create pull request, and then your part is done - we'll merge and release your mission when it's good to go.

We may leave comments on the pull request itself to request changes, but if you don't pay attention to this we'll just ping you in discord eventually. Reviewers may also sometimes make their own adjustments to the PR, in this case make sure to fetch + pull in GitHub Desktop before making additional changes.

## Later: keeping your local copy of the repository up to date

When you come to making your next mission, you may find the repo has been modified by others. To get up to date, switch back to the "master" branch and do a fetch and pull. Similarly to when we opened the pull request, you will see a notification that your branch is so many commits behind the master branch. If necessary you can rebase the master branch on your branch, or create a new branch with the source as "master".