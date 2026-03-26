## Introduction/Overview
Here are some of the stuff that may be helpful to boost your productivity. Some of them takes a little bit of set ups, some of them you can use right "out of the box". You can choose to use them or not use them it's totally up to you.

# VS Code
## List of helpful keyboard shortcuts (default unless otherwise stated)
`Ctrl + shift + p` — command palette

`Ctrl + f` — find (add shift to find globally — for all files)

`Ctrl + h` — find and replace (add shift to find and replace globally)

`Ctrl + g` — navigate to line

`Alt + up arrow` or `Alt + down arrow` — moves the line(s) of code up or down

`Ctrl + shift + {` — fold the brackets (eg. a method, if statements, while loops, etc.)

`Ctrl + shift + }` — unfold the brackets

`Ctrl + k` then `ctrl + o` — open folder

`Ctrl + pgup` or `ctrl + pg down` — go down the editor in that order (ctrl + tab cycle through the most recently opened tabs, not the one you see that’s right next to your file)

`Ctrl + /` — comment, uncomment out line(s) of code selected (in order to uncomment, everything have to be commented, otherwise it will just add another pair of //)

`Ctrl + space` — brings out [**intellisense**](https://code.visualstudio.com/docs/editing/intellisense). The auto-method-completion tool. It's the thing that pops up when you starts typing

ctrl + ` — brings out the terminal

`Ctrl + w` - closes the current tab/file

## Helpful plugin
Git lens. Install it via VScode's extention (click `ctrl + shift + x` to bring it out) -- it display commit author info and date info among other stuff right next to the lines when you edit them, very useful for tracing data flows

# Git
## Git alias
You can read more about them [here](https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases) but essentially aliases are things you can call in git to run as a shorthand for certain things (you can see from the list I have a very cool log)
Core editor allows you to edit things in vscode rather than built in VIM (default).
```
[alias]
	st = status
	lg1 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)' --all
	lg2 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)'
	lg = !git lg1
[core]
	editor = code --wait
```

### How to set this stuff up.
1. If you have vscode installed. Run `git config --global core.editor "code --wait"` -- this makes your default core ediator as vscode. So now for commits messages, rebasing options, etc., you use VScode isntead of vim.
IMPORTANT: if you have vscode as your default editor, you must **save** (one of the way is by clicking `ctrl + s` or go to the command palette and search for `File: Save` or `File: Save All Files`) before you exit/closes the pop up window! OTHERWISE GIT WILL NOT SAVE WHAT YOU WROTE.
2. Run `git config --global`, and VS code will open a new page, paste in:
```
[alias]
	st = status
	lg1 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)' --all
	lg2 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)'
	lg = !git lg1
```
Save your work, close the tab/window

What `git lg` (same thing as `git lg1`) logs:
1. Commit hash in bold blue
2. Relative time to commit in green
3. Commit Message subject in white
4. Author name in dim white
5. Decoratoins (branch names, tags) in auto color
6. Declares ALL branches
What `git lg` looks like:
```
*   647894c - (20 hours ago) Merged origin/dev for deletion of alignhub and comments - SamJinLi (HEAD -> intake20, origin/intake20)
|\
* \   93ce9ca - (21 hours ago) Merged 'origin/dev' into intake20 for shooter motor comment updates - SamJinLi
|\ \
* \ \   e01a2c4 - (22 hours ago) Merge miscellaneous dev updates, details below - SamJinLi
|\ \ \
* \ \ \   9c64b72 - (22 hours ago) Merged 'origin/dev' into intake20 for test button comment updates - SamJinLi
|\ \ \ \
* \ \ \ \   617b835 - (23 hours ago) Merged dev into intake20 - SamJinLi
|\ \ \ \ \
* | | | | | b411546 - (13 days ago) pid tuned for arm - team laptop commit
* | | | | | 231bb86 - (13 days ago) tuned pid and made commands work - team laptop commit
* | | | | | eb9245e - (2 weeks ago) set up command to 0 and 7. havent tuned pid but set up for it - team laptop commit
| | | | | | *   9d510cb - (20 hours ago) Merged latest dev with LED -- very clean no conflicts - SamJinLi (origin/54-add-led-effects, 54-add-led-effects)
```
What lg2 logs:
1. Short commit hash in bold blue
2. Full author date in bold cyan
3. Relative time to commit in green
4. Decorations
5. Commit subject on a second indented line
6. Author name after the subject
7. Only for the branch you're and branches that interact with the branch you're on
What lg2 looks like:
```
*   647894c - Tue, 24 Mar 2026 23:26:18 -0700 (20 hours ago) (HEAD -> intake20, origin/intake20)
|\            Merged origin/dev for deletion of alignhub and comments - SamJinLi
| * 619b29f - Tue, 24 Mar 2026 22:24:59 -0700 (21 hours ago) (origin/dev, origin/HEAD, dev, combining-old-auto-with-auto30)
| |           Remove obsolete AlignHub.java (#153) - Copilot
| * 23f1be7 - Tue, 24 Mar 2026 22:22:40 -0700 (21 hours ago)
| |           Fix Javadoc motor group labels in ShooterSubsystem (RPM/RPS follow-up) (#151) - Copilot
* | 93ce9ca - Tue, 24 Mar 2026 22:17:28 -0700 (21 hours ago)
|\|           Merged 'origin/dev' into intake20 for shooter motor comment updates - SamJinLi
| * fccc248 - Tue, 24 Mar 2026 22:16:50 -0700 (21 hours ago)
| |           Updated comments (#156) - Samuel Li
* | e01a2c4 - Tue, 24 Mar 2026 21:55:25 -0700 (22 hours ago)
|\|           Merge miscellaneous dev updates, details below - SamJinLi
| * 30c031c - Tue, 24 Mar 2026 21:54:49 -0700 (22 hours ago)
| |           Fixed #103: stop swerve after cmd ends (#112) - Samuel Li
| * cf08ff3 - Tue, 24 Mar 2026 21:53:48 -0700 (22 hours ago)
| |           Deleted duplicate swerve assignment in alignhub (#109) - Samuel Li
| * 8243454 - Tue, 24 Mar 2026 21:53:13 -0700 (22 hours ago)
| |           Added an epsilon of 0.001 for alinging (#107) - Samuel Li
| * 1ca7967 - Tue, 24 Mar 2026 21:42:52 -0700 (22 hours ago)
```
## `git switchnum`
I made a custom git command where you can run `git switchnum [branch number]` and it will grab the branch number for you when you switch so if you have long branch names you don't have to worry about typing them. Can be avoid if we have shorter branch names lol.
Read more about it [here](https://docs.google.com/document/d/12kdzvz3JHujFGJ6i00l_DZkHvf_U4X4Pubodkcc7ni8/edit?usp=sharing). That's the note I wrote to myself in case if I want to do it again so it doens't look nice but it should get you to where you want.