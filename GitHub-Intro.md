## Branches
So there are always at least 3 main branches:
* final/playground
* final/trunk
* master

When solving an issue:
* create a branch with the name **issue/"your issue name"** from the last commit in **playground**

* When the issue is solved merge **feature/"your issue name"** into **playground** (where others can check it out)

* Make a **pull request** to merge the **playground** into **feature/trunk**.
Here, all developers may analise the changes and only when all of them agree the merge is made.

* After the conclusion of a big feature (complete layout, etc.) the **feature/trunk** must be merged to the **master** branch where only clean and fully functional states of the app must be present.

Example:
![Git flow](https://github.com/danimite94/HORUSAI/blob/master/Git%20flow.png)