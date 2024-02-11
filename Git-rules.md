### **Git Rules**

***
Table of Contents
* [Branches](#branches)
* [Creating a New Sub-Branch](#creating-a-new-sub-branch)
* [Commit Messages](#commit-messages)
* [Making a PR](#making-apr)
* [Keeping Commits Clean](#keeping-commits-clean)
* [Pushing to the Main Branch](#pushing-to-the-main-branch)

## Branches

***
* `main`: Production-ready branch. Only code from 'code' can be merged with 'main'.
* 'develop': Branch that contains all the preproduction code from the team members. Code from all other branches is merged with 'develop'.
* 'features': Branch that contains all the new features that are to be added to the project.
* 'bug': Branch that contains all bugs that have not been sorted out.

## Creating a New Sub-Branch
All the branches in this project will be based on the 'develop' branch. This is done because all the newest features will be located in 'develop' before they are in 'main'.
1. Go to 'develop':
'git checkout develop'
2. Pull the latest changes:
'git pull'
3. Create a new branch based on 'develop':
'git branch BRANCH/Name-of-sub-branch
Ex: Branch1/bug-1'
4. Go to the new branch:
'git checkout BRANCH
Ex: git checkout Branch1/bug-1'

## Commit Messages

***
All commits must follow the conventional commits [sepcification](https://www.conventionalcommits.org/en/v1.0.0/).

