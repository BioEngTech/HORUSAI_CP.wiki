## Branches
So there are always at least 3 main branches:
* final/playground
* final/trunk
* master

When solving an issue:
* create a branch with the name **feature/"your issue name"** from the last commit in **final/playground**

* name your comit in your own branch with the name **feature/"your issue name" or with the name **feature/"#issue_number"**

* When the issue is solved merge **feature/"your issue name"** into **final/playground** (where others can check it out)

* Make a **pull request** to merge the **playground** into **final/trunk**.
Here, all developers may analise the changes and only when all of them agree the merge is made.

* After the conclusion of a big feature (complete layout, etc.) the **final/trunk** must be merged to the **master** branch where only clean and fully functional states of the app must be set.

Example:
![Git flow](https://github.com/danimite94/HORUSAI/blob/master/Git%20flow.png)

## Basic tutorial
If sourceTree is used:
* Checkout in **final/playground** branch and press __pull__
* Create a branch with the correct name
* After the changes __commit__ (with the message FIXES #numero) and __push__
* Press __merge__ of the new branch to **final/playground**
* Ensure everything is ok
* In github.com, choose the branch **final/playground** and click __pull request__ to **final/trunk**
* Once the code reviews are accepted, merge the branch and eliminate the branch **issue/"your issue name"**

If command line is your thing:
* `git clone https://github.com/BioEngTech/HORUSAI.git`
* `git checkout final/playground`
* `git branch issue/novo_butao` (just an example)
* after changes -> `git commit -m "butao associado ao login finalizado FIXES #4"` ; `git push origin HEAD`
* `git checkout final/playground`
* `git merge issue/novo_butao`
* In github.com, choose the branch **final/playground** and click __pull request__ to **final/trunk**
* Once the code reviews are accepted:
`git checkout final/trunk
git merge final/playground`
* `git branch -d issue/novo_butao ; git push origin HEAD`

# GitHub Pull Request Builds
The answer was mainly in [github pull request buils](https://medium.com/@mreigen/integrate-jenkins-builds-into-github-pull-requests-33bc053d6210)\
Note that besides this, a new webhook is automatically created in the github where localhost must be changed to the correct IP address.


## Git ignore
To ignore those annoying files go to [ignora essa porra](https://stackoverflow.com/questions/107701/how-can-i-remove-ds-store-files-from-a-git-repository)