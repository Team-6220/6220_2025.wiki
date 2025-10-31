# Git commit standards
## Why?
In short:
1. Easier to look back on
2. Make you look at your commit again and make sure you're aware of the things commited

## How do I do it?

You can also do this in github desktop... below is the way to do it in vscode's editor.

If you haven't, type `git config --global core.editor "code --new-window --wait"` into your terminal, this allows you to use VS code to edit things instead of VIM. (Note: Wanna change back? do `git config --global core.editor "vim"`)

1. Type `git add .` for everything you wanna commit or do an interactive staging [git book on interactive staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging), then `git commit`

2. `alt` and `uparrow` to move the lines that says "modified/deleted/newfile/whatever: path/to/your/file" to the 2nd linethen just hit `ctrl` and `/` at the same time to uncomment it, then put an quick explanation for your changes.
Example:
<img width="1919" height="1030" alt="Example for commit message" src="https://github.com/user-attachments/assets/b93fd84a-6a7d-4da4-8028-fc68835166bd" />
NOTE: If you realized that these changes are not to be made or want to add stuff to it, just hit `x` button on top (**do NOT** press `ctrl` and `s` because that will save your commit message and commit it), do your changes, **save your changes**, run `git add .` then `git commit` again, you should get your message back.

3. After you're done with explaining everything you did, hit `ctrl` and `s` to save your commit message, then press the `x` button (or ctrl w just exit that window) then you should be committed.

NOTE:If you exited the commit and made additional changes: when you save at the end, it'll ask you to compare or overwrite the newer message with an older one, I recommend compare them and search for everything under "changes to be comitted" from the newer version to be addressed in the green part (you're message), then just hit on the top the check mark that says "Use your changes and overwrite file contents". You can edit the right side (green side) if you realized you didn't address anything and still do the checkmark afterwards. Picture attached
<img width="1919" height="1033" alt="Overwrite commit messages" src="https://github.com/user-attachments/assets/a9110186-a883-4919-85d5-28807daa347c" />
