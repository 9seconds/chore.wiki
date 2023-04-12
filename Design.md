This document describes a design of chore and structured in a following way:

1. It explains a problem that chore should solve and tries to define boundaries where it is not applicable
2. It gives a list of features that chore is based upon
3. It explains why each feature looks like it looks

# A problem

Each projects has its cadence and each developer has its own cadence. This cadence is defined by various things:

1. Meetings / discussions / social interactions
2. Contribution to a project
3. Maintaining ceremonies that are not directly related to explicit contribution to a project (CI/CD, sshing to different machines and so on)

Meetings and other social activities are organized by calendars, coffee machines, water coolers, smoking points, team buildings and so on. chore won't probably be very useful here. A small statically linked binary won't help you in small talks.

chore won't also probably help you to contribute to project. This contribution is about LSPs, text editors, PRs, IDEs, copilots, AI assistance and other shenanigans. I doubt that chore is useful in finding nasty bugs or correct variable naming. There are better tools, use them.

chore is about helping in routine day-to-day activities. It could be that you have a Jenkins job that produces a lot of logs you need to navigate. Or your software collects a dump of logs you need to search. Or you need to rsync some dump to repopulate your environment. If you use `Ctrl+R` in your shell to find some command and reexecute it as is (or almost as is), this is it: a chore oneliner!

Sometimes you create your own scripts and put them in ~/.bin or /repos/project/tools and execute. Such scripts are also perfect candidates for a chore title.