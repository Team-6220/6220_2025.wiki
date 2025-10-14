# Where should you start?
There are a few options that you can use to initailize a git repo and publish it to github (or other servors), I will only show the easiest one through Github desktop.

All options require you to create a WPIlib project before hand. You can look into that [here](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/creating-robot-program.html)

Option 1: through Github Desktop
1. Open github deskop --> upper left corner --> new repository

2. Paste the name of your WPILib project (or the name folder that contians all the code) into `Name` and **for local path you do the parent folder of the folder that contains all your code**
For example: If I have a WPIlib project, `6220_2026` and it's on my `E:/Desktop`, I want to type `6220_2026` into the `Name` section and choose `E:/Desktop` on the local path. DO NOT do `E:/Desktop/6220_2026` because Git will make a new folder called "6220_2025" and your path will look like `E:/Desktop/6220_2026/6220_2026` while all your project is in `E:/Desktop/6220_2026`.

If you did it right you should see on the bottom left corner "Commited just now: Initial Commit" -- that's github desktop automatically tracking everything in that folder

3. After you createa a repository, go up to the top right cornor that says `Publish Repository` --> choose Team-6220 under organization. If you want to, you can change the name here. This is the name that will be shown on our team's github and the name of other people's clone. It is better if you keep them the same though to avoid confusion.

Note: unclick `Keep this code private` because FRC requires all code to be public if you want to use anything from it on the next year

4. Click `Publish Repository` and you should be good!
Note: You need to at least be a member or a owner to create repository in the team(not an outside collaborator)

5. Verify the repo has been created by getting on to the Team-6220 organization Github page

# What should I do now?
If this is for competition, you should set up a `dev` branch, and make `dev` the default branch (optional but strongly recommanded). You should make a dev/main protection so that people can't just straight merge into them and contaiminate them. [Look at our 2025 repo for an example](https://github.com/Team-6220/6220_2025/settings/rules)

Note: All branch rules are optoinal. If you want to add more rules you can, just make sure you know what they are. For example at the time this is written we do not have require linear history on for neither `dev` nor `main` because we don't need it. If you think it is a good idea and you're willing to teach everyone how to keep a linear history, I would recommand turning that on because that would make git workflow cleaner.