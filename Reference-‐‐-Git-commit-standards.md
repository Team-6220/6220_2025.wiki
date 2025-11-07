# Git commit standards
## Why?
In short:
1. Easier to look back on
2. Make you look at your commit again and make sure you're aware of the things commited

## How do I do it?
### Through Github Desktop (easier)
0. Make changes & save your files
Open github desktop, choose the right repo and branch from the top bar
1. Click on the check box on the left to stage/unstage files that you want to commit. You can click on each file to see what you changed and click on each line that's changed if you want to have multiple commits for the same file.
Note: Make sure you have both the left and right side selected if you changed something. The left is the original line that you deleted, and (if you changed it), it will show up on the right. If you just added something it will just show up on the right. If you deleted something it will only show up at the left.

2. Write a descriptive commit title, located at the bottom left hand.
Note: Unless if you just modified 1 file (which is unlikely), you will have to write a summary of what you did (e.g. `Deleted defaut comments to make things look nicer`; `Changed aiming from camera relative to robot relative`). This will show up as the title when you click "history" on the top right corner.

3. Write a detailed commit description. Right click on each file you've changed and choose "copy relative path", paste it into the description, then write about what you changed in that file.

4. Commit the changes. If you want your commit to be on the remote repo and for other people to see, push them. If you just want to keep it for yourself and undo it later to make it better, don't push.
Note: Once you push it's hard to revert it.

***
Discarding in github desktop:
### Why discard?
If you want to delete all your changes or specific lines of changes, you can discard them by right clicking on the file/line that you modified.
Important Note: **You will not be able to restore the discarded changes/additions**. If you would want to keep it, stash it instead.

Stashing in github desktop:
Right above the list of files changed there's a line that says "x changed files". Right click over it and choose "stash all changes". You can reapply it whne you're ready by clicking on "Stashed Changes" right above the commit message or run `git stash list` to see it in the command line.
### Through Powershell in VSCode
Note: you can call out the powershell by clicking `ctrl` and ``` at the same time.

If you haven't, type `git config --global core.editor "code --new-window --wait"` into your terminal, this allows you to use VS code to edit things instead of VIM. (Note: Wanna change back? do `git config --global core.editor "vim"`)

1. Type `git add .` for everything you wanna commit or do an interactive staging [git book on interactive staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging), then `git commit`

2. `alt` and `uparrow` to move the lines that says "modified/deleted/newfile/whatever: path/to/your/file" to the 2nd linethen just hit `ctrl` and `/` at the same time to uncomment it, then put an quick explanation for your changes.
Example:
<img width="800" height="429" alt="Example for commit message" src="https://github.com/user-attachments/assets/b93fd84a-6a7d-4da4-8028-fc68835166bd" />
NOTE: If you realized that these changes are not to be made or want to add stuff to it, just hit `x` button on top (**do NOT** press `ctrl` and `s` because that will save your commit message and commit it), do your changes, **save your changes**, run `git add .` then `git commit` again, you should get your message back.

3. After you're done with explaining everything you did, hit `ctrl` and `s` to save your commit message, then press the `x` button (or ctrl w just exit that window) then you should be committed.

NOTE:If you exited the commit and made additional changes: when you save at the end, it'll ask you to compare or overwrite the newer message with an older one, I recommend compare them and search for everything under "changes to be comitted" from the newer version to be addressed in the green part (you're message), then just hit on the top the check mark that says "Use your changes and overwrite file contents". You can edit the right side (green side) if you realized you didn't address anything and still do the checkmark afterwards. Picture attached
<img width="800" height="429" alt="Overwrite commit messages" src="https://github.com/user-attachments/assets/a9110186-a883-4919-85d5-28807daa347c" />
