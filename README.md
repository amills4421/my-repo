Here is the git log for the changes I made to this repo

<img width="644" height="166" alt="image" src="https://github.com/user-attachments/assets/259c30e7-63bd-4900-884c-b76427e9d04b" />

I first created all the files in a local directory, made a local repo just using `git init`, and then made a remote repo where I eventually push my changes into using `gh repo create my-repo`. From there I used the `git checkout -b` command to make branch A, edited the txt file, committed changes, swtiched back into master and did the same thing for branch B.

Once I had both branches created and edited I used `git merge A` into master with no conflict and repeated that with branch B. Here is where we had a merge conflict because both branches A and B change the same line in two different ways.

To Fix this I used my editor `nano spec.txt` to remove the conflict markers and added the functionality of both branches A (printing as dollars) and B (printing as cents in a given format).
