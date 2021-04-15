# Workflow

## Extended GitFlow Branching
We use a specific branching model, which extends the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching model. The GitFlow branching model defines five specific types of branches.

### 1. Main
The **main** branch is the origin and first branch of the project. It contains only stable, working releases of the project. You should never push to it and it gets only extended by finishing a **release** or **hotfix** branch per merging. A **main** branch should always get a versioning.
### 2. Development
The **development** branch is the main branch for implementing new code. At the beginning it is forked off from the main branch and contains unstable versions of the project (complete history of the project). You should avoid pushing changes to it directly and consider implementing changes via a new branch. It is recommended, that it should only get extended by finishing **feature**, **release** and **hotfix** branches per merging.
### 3. Release
The **release** branch is a temporary branch, which prepares stable versions of the **development** branch for merging into the **main** branch. Once created, it's forked for from the current state of the **development** branch and shouldn't get any new implementations (e.g. **feature**). Commits to this branch should only contain bugfixes, refactoring and documentation. Once finished, it is merged back into **development** and into the **main branch**. The release should always get a versioning, which is also taken by the **main** branch as current working version.
### 4. Feature
The **feature** branch is a temporary branch, which can exist multiple times inside the project. It's main purpose is to deliver new features and implementations to the **development** branch thus being the main branch to implement different requirements. Once created, it's forked from the current state of the **development** branch merges back into it, once finished.
### 5. Hotfix
The **hotfix** branch is a temporary branch, which should get created when the current released **main** isn't working correctly. It's forked from the latest **main** version and once finished, it should get merged into every other branch or at least back into **main** and **development**.
### 6. NEW: Fix
The **fix** branch is a temporary branch, which should get created when the current development branch contains a specific bug or issue, which shouldn't get dissolved into a **feature**. It should be merged into **development** as well as **release** branches.
### 7. NEW: Refact
The **refact** branch serves the same purpose as the feature branch, but with the constraint of containing purely commits regarding refactoring.

## Coding Guidelines
For our javascript code we follow the [MDN Guidelines](https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript), for HTML the [W3C Guidelines](https://www.w3schools.com/html/html5_syntax.asp) apply.
We respect community guidelines from the libraries we use.

## Code Review Guidelines
For our code review guidelines we take inspiration from [Google's Engineering Practices documentation](https://google.github.io/eng-practices/review/reviewer/). Our general approach to code review is getting an overview over the pull request first, than reviewing the main parts of the change and third dealing with the rest (additional information [here](https://google.github.io/eng-practices/review/reviewer/navigate.html)). We do not want to spend to much time on code reviews. Therefore **we focus on keeping our pull requests small in size**. Reviewers should spent not more than 30 minutes on a code review.

### What do we look for:
In general we follow the advice from google's engineering practice found [here](https://google.github.io/eng-practices/review/reviewer/looking-for.html).

Our main focus is:
1) Does the code solve the issue it is linked to?
2) Does the code follow our coding guidelines?
3) Is the code more complex than it needs to be?
4) Is the code readable for other engineers?
5) Might the code conflict with any upcoming changes?

### How we give Feedback:

Giving valuable feedback in a respectful manner is our main goal as a reviewer.
- We respect each others work and do not easily dismiss any contribution to our project.
- We focus our feedback on the code and not the author of the code.
- We stay humble and know that there is never a perfect solution.

The blog posts from [Philipp Hauer](https://phauer.com/2018/code-review-guidelines/) and the [Chromium Dev Teams](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/cr_respect.md) guide our efforts on respectful code reviews.

## Additional Guidelines
While we stick to those branching principles we extend those with some implementing conventions:
### No direct pushes to development
Every commit will take place in either a **feature**, a **release**, a **fix** or an **hotfix**. Only the initial commits can be direct pushes to the underlying branch (e.g. **main** and **development**).

### Quality Control
Before every merge a Code-Review needs to be done. One `Reviewer` is the minimum requirement for approving a pull request. It is the `Reviewers` responsibility to merge an approved pull request. If a merge conflict occurs the code author and reviewer work together in order to resolve the merge conflict.

### Every issue is a new branch
To prevent searching for the right branch(es) when working on one or more issues, every issue should get formulated as a specific **feature** or **hotfix**, so that a separate branch can be created for it.

### Notification on hotfix
Once there is the need to create an **hotfix**, every member should get informed, so they can prepare to merge the hotfix in their current working branch (**feature**).

![branch flow graphic](https://cdn.discordapp.com/attachments/785428376310775827/786953896819818516/GitGraphs.png)

## Naming conventions inside git/GitHub
To provide consistency over the whole project - we decided to give all places on GitHub, which are accessible by us or future developers a specific naming convention:

### Issue and branch naming convention

#### Issues:
- Issues are automatically assigned a number by github.
- Labels are assigned according to the issues role in gitflow
- Every Issue is given a descriptive title

#### Feature:
When creating a specific branch this issue number is used for reference. The branch name begins with the assigned label. After the number, a shortened version of the issue title follows in pascal case. Pls reference detailed syntax below.

- Syntax:`label/#number_ShortTitle`
- Example: `feat/#42_AddUserImageToProfile`

#### Branch Labels:
- `feat`
- `refact`
- `fix`
- `hotfix`
- `release`

### Commit Message Conventions
For the commit title the label and number are taken from the branch. A short title for the commit message is given in conventional English. If deemed necessary, a commit description should be given outlining the code changes in this commit.

- Syntax for commit title: `label/#number: Short title`
- Example for commit title: `feat/#42: Added user image to profile`
- git command-line command for title with description: `git commit -m "Title" -m "Description .........."`

### Wiki
Everything inside the wiki should be preferably in English. In some situations, a German version can be used instead.
