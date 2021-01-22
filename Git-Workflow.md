# Git Workflow

**For each new feature, first make sure your main branch is up to date:**

```
git pull origin main
```

**Commit any local changes and** t**hen create a new feature branch with a descriptive name, ie 'automate-notifications':**

```
git checkout -b new-feature-name
```

**When ready to publish, push changes to feature branch, if it's the first push:**

```
git push -u origin new-feature-name
```

**Every push after the first:**

```
git push origin new-feature-name
```

**After completion, have Flex test your feature too with:** 

```
git checkout new-feature-name 
``` 

**After you both approve, switch back to the ```main``` branch:**

```
git checkout main
```

**Then pull ```main``` into your branch in case there were any changes:**

```
git pull
```

**Resolve any merge conflicts.**

**Submit **Pull Request** on Github and team lead will do a final check and integrate the new branch.**

1. Click **Pull requests** tab

1. Click **New pull request**  

1. Choose the ```new-feature-name``` you want to be pulled into ```main```

1. base:```main``` ← compare: ```new-feature-name```

1. Click *Create pull request*  

1. **After the team lead confirms it's integrated into Github it can be deleted from your local repo and you can start a new feature branch:**

```
git branch -d feature-branch-name-that-was-approved
```

**Other Git Notes:**

- *Use* ```git log``` *to review what commits have happened on your current branch.*
- *Use* ```git branch``` *to confirm that you are on the correct branch.*
- *Use* ```git status``` *to see whether you have staged or unsaved files.*
- *Start each commit message with a present tense verb, ie 'Create, Add, Remove' and leave off period from the end, [aA resource](https://chris.beams.io/posts/git-commit/).*
- *All frontend and all backend shouldn't be on one respective branch and instead, each sub-feature in each should have a separate branch.*
- *Please make the commit message very descriptive and commit for every small piece added/completed or every 15 minutes, whichever makes more sense for more complex items.*
- *When you add your EOD commit, please add the next thing you were about to do to the commit message.*
- *Please do not work on the same branch on different machines as any other person as that's nearly a sure way to get merge conflicts. Instead, I think we should share a live session on the same branch, as needed for collaboration.*
- *Link to open.aA.io 'Git Workflow' page [https://open.appacademy.io/learn/swe-in-person/mern-stack-curriculum/git-workflow](https://open.appacademy.io/learn/swe-in-person/mern-stack-curriculum/git-workflow).*