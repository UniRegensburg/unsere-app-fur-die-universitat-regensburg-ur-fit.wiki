# Workflow

## Extended GitFlow Branching
We use a specific branching modell, which extends the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching modell. The GitFlow branching modell defines five specific types of branches.
### 1. Master
The **master** branch is the origin and first branch of the project. It contains only stable, working releases of the project. You should never push to it and it gets only extended by finishing a **release** or **hotfix** branch per merging. A **master** branch should always get a versioning.
### 2. Development
The **development** branch is the main branch for implementing new code. At the beginning it is forked off from the master branch and contains unstable versions of the project (complete history of the project). You should avoid pushing changes to it directly and consider implementing changes via a new branch. It is recommended, that it should only get extended by finishing **feature**, **release** and **hotfix** branches per merging.
### 3. Release
The **release** branch is a temporary branch, which prepares stable versions of the **development** branch for merging into the **master** branch. Once created, it's forked for from the current state of the **development** branch and shouldn't get any new implementations (e.g. **feature**). Commits to this branch should only contain bugfixes, refactoring and documentation. Once finished, it is merged back into **development** and into the **master branch**. The release should always get a versioning, which is also taken by the **master** branch as current working version.
### 4. Feature
The **feature** branch is a temporary branch, which can exist multiple times inside the project. It's main purpose is to deliver new features and implementations to the **development** branch thus being the main branch to implement different requirements. Once created, it's forked from the current state of the **development** branch merges back into it, once finished.
### 5. Hotfix
The **hotfix** branch is a temporary branch, which should get created when the current released **master** isn't working correctly. It's forked from the latest **master** version and once finished, it should get merged into every other branch or at least back into **master** and **development**.