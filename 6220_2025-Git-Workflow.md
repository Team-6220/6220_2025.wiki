# Overview
The Git workflow for the 6220_2025 software uses 3 types of branches: "**main**", "**Development**", and **Issue specific branches**.  All code changes are tracked by using the GitHub "Issues".  Descriptions of the different branches, use of Issues, and development process are presented below.

# Branch Descriptions

## "main" branch
The "**main**" branch is meant to contain competition ready software.  The code should be cleaned up, free of any test code, commented properly, and follow the Google Java coding style.  The "**main**" branch is updated by **system testing** the "**Development**" branch on Nessie, then merging it to "**main**" if all tests pass.  

## "Development" branch
The "**Development**" branch is meant to contain working, **unit tested** code.  The code should be cleaned up, free of any test code, commented properly, and follow the Google Java coding style.  The "**Development**" branch is updated by **unit testing** an **Issue specific branch** on Nessie, then merging it to "**Development**" if all tests pass.

## Issue specific branches
**Issue specific branches** are used to develop and test code changes.  Each Issue should have its own corresponding branch.  During development, there are no restrictions on the type or quality of code that can be checked into these branches.  However, in order to merge the changes into the "**Development**" branch, the code must be cleaned up and unit tested.

# Code Change Workflow
All code changes are initiated by creating an Issue.  The issue is used to create **Issue specific branches**, where code changes can be developed and tested.  The code changes are then propagated to the "**Development**" and "**main**" branches.  An overview of process is shown below.

![RoboticsGitFlow2](https://github.com/user-attachments/assets/54391fd0-500c-43ff-b371-fc77cb98994d)

## Updating the "Development" Branch
The 6220 software uses the following procedure for checking changes into the "**Development**" branch:
1. Create an Issue describing what you're working on.
   * Go to the [Issues](https://github.com/Team-6220/6220_2025/issues) tab and click on "New issue".
   * Fill out title and description.  May include links, pictures, background information, conversations, thoughts, etc.
2. Create an **Issue specific branch** ([example video link](https://youtube.com/shorts/FJet4ySW_Ek?si=CZyV-cxZNE7YHOsq)).
   * Open your Issue and click on the "create an issue" link on right hand panel.
   * In the pop-up window under "Branch Source", select "Development_Branch".
   * Click on "Create branch" button.
   * Note: Pull requests from this branch will automatically be linked to this Issue.
3. Do work on your **Issue specific branch** until you're ready to commit your changes.  Make sure to only stage changes related to your Issue.
```
     git add <filenames>
     git commit -m "your commit message"
``` 
4. If the "**Development**" branch has changed while you were working and you haven't done a previous pull request from the **Issue specific branch**, then rebase your **Issue specific branch** first.  Here's a [tutorial video](https://www.youtube.com/watch?v=DkWDHzmMvyg) on rebasing.
```
     git fetch origin
     git rebase origin/Development_Branch
```
5. If you have a merge conflict, resolve all of them. Here's a [tutorial video](https://www.youtube.com/watch?v=zOnwgxiC0OA) on how to do it.  Commit the changes that resolved the merge conflict.
```
     git add <filenames>
     git commit -m "your commit message"
```
6. Unit test your changes on Nessie.
7. Push your changes.
```
     git push
```
9. Do a pull request to merge your changes into the "**Development**" branch.
   * Choose: Development_Branch
   * Request a code review
   * Choose: Squash & Merge

**Note**: You can do multiple pull requests from a single **Issue specific branch**. Breaking your changes into a series of smaller, logically modular commits can make it easier to manage the changes.  However, do NOT rebase your **Issue specific branch** if you have already merged a commit to the Development branch (this will mess up the history of the Development branch).

## Updating the "main" Branch
The 6220 software uses the following procedure for checking changes into the "**main**" branch:
1. Perform **system test** with "**Development**" branch on Nessie.
2. If all tests pass, do a pull request to merge the "**Development**" branch into the "**main**" branch.

# Best Practices for Preparing a Commit for a Pull Request
1. **Make small, focused commits** – Try to make each commit a single logical change (e.g., "Tune Elevator PID filter", not "Get robot working").
2. **Stage intentionally** – Selectively stage files to control what’s included.
3. **Test before committing** – Ensure your changes work and don’t break existing code.
4. **Keep history clean** - Avoid committing debug/temporary code.  Consider squashing commits before merging.
5. **Write clear, concise commit messages** – Use imperative mood (e.g., "Fix login bug", "Add input validation").
   * **Format**:
     * First line: Short summary
     * Blank line
     * (Optional) Detailed explanation
   * **Example**:
~~~
          Add PID filter to Elevator motor control

          Elevator was functional using just the Feed Forward but the movement was jerky.`
          Added PID filter to smooth out acceleration and movement.`
~~~