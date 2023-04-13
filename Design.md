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

Sometimes you create your own scripts and put them in `~/.bin` or `/repos/project/tools` and execute. Such scripts are also perfect candidates for a chore title.

So, what chore script is? chore script is a snippet created to perform some mundane action related to your project: from running make with some parameters to getting dumps of production environment. There is a ideologically close concept called [runbook](https://en.wikipedia.org/wiki/Runbook) and even some [software](https://www.rundeck.com/) around but this jumps further and tries to scale it to the teams. chore is for personal usage. You probably need to author all these scripts, at least I recommend.

You can look at it from other angle. There is some amazing thing called [$0-dispatch pattern](https://www.oilshell.org/blog/2020/02/good-parts-sketch.html#the-0-dispatch-pattern-solves-three-important-problems) I've used a lot. A good idea about this approach is that you create an ad-hoc script that immediately turns into an environment you execute your snippets in. This helps composability of such snippets, provide a natural way of sharing secrets, environment variable, configurations etc. To some extent, chore is a logical continuation of that very simple idea, that is exposed in a separate program to avoid some specifics that I personally find limiting. But spiritual ancestor is $0 dispatch, of course.

Even if you do not care about oilshell, I would wholeheartedly recommend you [their blog](https://www.oilshell.org/blog) as one of the best tech blog around.