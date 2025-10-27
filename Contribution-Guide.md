# Description

This covers using GitHub and its desktop app to contribute missions to GC.

## Setup

First of all, you will need to sign in to GitHub or create an account if you don't have one already.

Also visit https://desktop.github.com/download/ to download GitHub desktop, and run the installer.

![Screenshot 2025-01-12 091358](https://github.com/user-attachments/assets/499ebacb-2df2-4461-8e13-954b9e865d17)
Once installed, click Sign in to GitHub.com and use the same account you created earlier to authenticate your GitHub desktop app with your GitHub account.

## Branching from gc-reforger-missions

While logged in to GitHub, visit https://github.com/Global-Conflicts-ArmA/gc-reforger-missions and click "x Branches" then click [New Branch](https://github.com/Global-Conflicts-ArmA/gc-reforger-missions/branches) at the top right.

<img width="642" height="340" alt="image" src="https://github.com/user-attachments/assets/8548d224-cf74-44d4-9d2d-0b58aa053cc1" />

On the "Create a branch" popup, make sure the "Source" is set to "master", enter your new branch name (choose something that makes sense, like the name of the mission you're about to work on), then click "Create new branch".

## Downloading your repo and adding it to the workbench

In the GitHub desktop app, click Clone a repository from the internet, then choose gc-reforger-missions in the list, or clone from a URL and input: `https://github.com/Global-Conflicts-ArmA/gc-reforger-missions.git`.

![Screenshot 2025-01-12 092814](https://github.com/user-attachments/assets/7f0b4227-eeda-4c8f-96cd-f1c8722da56b)
<img width="1205" height="822" alt="image" src="https://github.com/user-attachments/assets/ef3e4f0b-89e4-4a62-b1f1-99af5a8bc670" />

<img width="1188" height="812" alt="image" src="https://github.com/user-attachments/assets/455f1259-bb56-46a5-a767-b22aa1b9f6aa" />

You have now downloaded the repository. To find where this is on your machine, click Repository -> Show in Explorer to open the folder in your windows explorer. Make sure it not not in a OneDrive folder.

### Switch branch
Click the "Current branch" at the top of GitHub Desktop and you'll get a dropdown of the available branches, select the one you created earlier to switch to it.
<img width="1187" height="811" alt="image" src="https://github.com/user-attachments/assets/8b046093-008a-4709-98f0-0713263c0f22" />

You'll see you've now switched to that branch and any commits will be made on that branch, **NOT THE MASTER BRANCH**.
<img width="1182" height="806" alt="image" src="https://github.com/user-attachments/assets/cbb84537-0ddc-4653-9301-12628785e597" />


Next, open the Arma Reforger Tools.

![Screenshot 2025-01-12 093137](https://github.com/user-attachments/assets/667416bf-f641-4c33-8453-85537a7570d6)

In the bottom left, click Add Project -> Add Existing Project. Now navigate to the repository we cloned a moment ago, and double-click the addon.gproj file. Once that's done, you should see Global Conflicts Missions in the list, and you can work in the Workbench on the addon like normal from here. Structure and content guidelines can be found [here](https://github.com/Global-Conflicts-ArmA/gc-reforger-missions/wiki/Mission-guidelines).

## Committing

Once you've worked on your mission and it is ready for submission, open GitHub desktop. You should see a list of changes shown on the left side of the window. In the bottom left, enter your mission name (i.e. COOP (12-24) Example by arc) and commit to your branch.

The commit now exists on your local git. To push it to your GitHub repository, simply click Push Origin at the top of your screen.

## Opening a pull request

In the GitHub website, visit the missions repository. You should see that your branch is 1 commit ahead of the master branch. Under this notification, click contribute -> Open pull request.

Or go to "Pull requests" and then click "New pull request" on the right.
<img width="1457" height="367" alt="image" src="https://github.com/user-attachments/assets/c9af3daf-66c3-4327-ba88-90ff79fd2bcc" />

Select your branch to make the pull request from as the "compare" input and "base" should always be "master".
<img width="1437" height="527" alt="image" src="https://github.com/user-attachments/assets/1a39f64d-3a90-46d5-b19a-09afcc0eb931" />


Add a title with your mission name, and put any information that we need to know in the description to review your mission. Click create pull request, and then your part is done - we'll merge and release your mission when it's good to go.

We may leave comments on the pull request itself to request changes, but if you don't pay attention to this we'll just ping you in discord eventually. Reviewers may also sometimes make their own adjustments to the PR, in this case make sure to fetch + pull in GitHub Desktop before making additional changes.

## Later: keeping your local copy of the repository up to date

When you come to making your next mission, you may find the repo has been modified by others. To get up to date, switch back to the "master" branch and do a fetch and pull and then create a new branch from the "master" branch. Similarly to when we opened the pull request, you will see a notification that your branch is so many commits behind the master branch.

If you want to keep working on a pre-existing branch but need the latest updates from the "master" branch you either click "Branch -> Update from master" or you can rebase the master branch on your branch by clicking "Branch -> Rebase current branch..." then select "master" and click "Rebase".