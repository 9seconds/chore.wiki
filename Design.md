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

I will try to express a problem that both $0-dispatch and chore is trying to solve:

1. Even the most creative work in the world has a long tail of mundane tasks everyone has to do on daily basis
2. Sometimes you want to express them in some scripts and put into Makefile, run.sh, etc. If you have a tools directory in your project, [npm scripts](https://docs.npmjs.com/cli/v9/using-npm/scripts), [Taskfile](https://taskfile.dev/) (or [shell one](https://github.com/adriancooney/Taskfile)), [go script](https://www.thoughtworks.com/insights/blog/praise-go-script-part-ii), this is literally it
3. These scripts need to be organized somehow, you should be able to move them from one place to another
4. Even mundane scripts have dull actions you also would like to delegate somewhere else
5. Scripts are usually need to access some secrets like passwords to production databases, a code to your personal safe in a bank, a name of your first pet and so on. You want to have some vault associated with a set of these scripts.

Now let's shape a harness of a program.

# Features

When I created chore, I wanted this list:

1. A way of management of scripts of different sizes: from oneliners to huge programs
2. Script could be implemented in any language. It can even be a binary
3. Script should be configured externally by named parameters (mostly)
4. Each parameter has its type, so there should be a way how to validate parameters according to some schema
5. There should be a way how to compose scripts that should go together, and allow recursive calls
6. Scripts should be organized in namespaces
7. Each namespace can be stored somewhere else, symlinks should be possible
8. Each script should have its own premanaged set of directories

## Namespaces

Namespace is just a way of _organizing scripts under the same umbrella_. You can think about either _directory_ or symlink to directory. Each namespace has scripts, script settings and secret vault.

The main requirement for namespaces is that they have to be movable. It means, if you rename a namespace or symlink a new one, all scripts should work just right. If these scripts require some namespace to exist, there should be a way how to refer to a current namespace without a concrete name.

Let's consider an example:

```console
$ chore run ns aargh
```

Here _ns_ is a namespace and _aargh_ is a script name. Let's imagine, that do runs another script from its home namespace:

```bash
chore run ns something
```

If you rename _ns_ to _sn_, this script won't work. That's why there is a magical notation, called `.` that represents a current namespace of the script:

```bash
chore run . something
```

In that case, you refer to the same namespace even if _ns_ is renamed to _sn_, no need to rework your scripts.

All namespaces are placed under `$XDG_CONFIG_HOME/chore` (or `~/.config/chore`) as directories. You can symlink your namespaces from git repositories there. For example, _ns_ namespace will be placed in `~/.config/chore/ns` but [XDG specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) allows to redefine it.
 
## Scripts

Scripts can be implemented in any language. Actually, they even should not be text files, they might be binaries. Just something that has executable bit set and that can be executed. chore usually refers to these executables as scripts, and even has a command that starts a text editor for your own modifications, but that's just for a very common usecase.

To have a script run by chore, it has to have executable bit. chore won't even try to run a file that looks like a script but has no such bit. Also, scripts should have a flat structure in namespace, no directories etc are allowed. Do not overcomplexify.

Here is how to run sc script from ns namespace:

```console
$ chore run ns sc 
```

and sc is expected to be placed in `$XDG_CONFIG_HOME/chore/ns/sc` (or `~/.config/chore/ns/sc` by default)

### Directories

All scripts have their own set of directories

| Environment variable | Default value                | Description                                                                        | 
| -------------------- | ---------------------------- | ---------------------------------------------------------------------------------- |
| `CHORE_PATH_DATA`    | `~/.local/share/chore/ns/sc` | Directory where persistent application data is stored.                             |
| `CHORE_PATH_CACHE`   | `~/.cache/chore/ns/sc`       | Directory for a data that is OK to lose.                                           |
| `CHORE_PATH_STATE`   | `~/.local/state/chore/ns/sc` | Directory for a that is not a cache, but not a persistent data. Logs, for example. |
| `CHORE_PATH_TEMP`    | `/tmp/...`                   | A neat temporary directory that will be removed after execution.                   |

All these directories exist when script is started. You do not need to create them, just use.

### Own cli dialect

When I've started to use early versions of chore, I became very angry separating two types of options: options for a script itself and arguments that look like an options. Let's take a look:

```console
$ chore run ns sc -d -t -a -b
```

How would I parse -d and -t by chore and pass -a and -b to a script as arguments? A usual way is to double dash it.

```console
$ chore run ns sc -d -t -- -a -b
```

That's fine but becomes quite tedious to insert. But when I had a script that had to be executed like (real example)

```console
$ chore run ns sc -d -t -- a -b -- lala -b -c
```

I decided that it is enough and I'll never ever repeat it again. So, that's why chore has its own little CLI dialect. The only thing I regret about but it gives so much benefits that I probably can live with it.

Chore has 3 types of values:

1. Flags
2. Keywords
3. Positionals

#### Flags

Here is an example of flag

```console
$ chore run ns sc +debug
```

Yes, with plus sign. A value of this flag will be visible in _sc_ as `CHORE_F_DEBUG` with a value `1`. Always. Any other value is something different and probably does not come from chore. If this environment variable was defined before, no luck, it will be overwritten.

If you want to clear a value, just use `_` prefix:

```console
$ chore run ns sc +debug +debug _debug
```

In that case, this environment variable won't be defined. This makes sense with [Recursion](#recursion).

#### Keywords

Keyword is a key and a value. Keys could be the same as in flags, there is no intersection. And it is possible to repeat keywords to make a list. A value is validated by a rule in a script config.

So,

```console
$ console run ns sc key=value
```

A validated value will be visible as `CHORE_P_KEY` environment variable. What if we have many definitons?

```console
$ console run ns sc key=value1 key=value2
```

`CHORE_P_KEY` will have `value2`. But if we want to have a list of all values, then use `CHORE_PL_KEY` instead. Its value will be `value1\nvalue2` (newline separated).

#### Positional arguments

Positionals are just normal arguments that you usually use. There are 3 important things worth to mention:

Positionals are viral. If positional is defined, then rest of arguments are also positionals:

```console
$ chore run ns sc +d argument +d k=v
```

with have a `d` flag and [`argument`, `+d`, `k=v`] list of positionals.

Positionals could have `:` prefix to treat it literally. So, if you want `+d` as a positional value, then do

```console
$ chore run ns sc :+d
```

If you want `:+d` as a value, then use `::+d`. Also, as usual, double dash means that here go positionals:

```console
$ chore run ns sc -- i am positional
```

### Recursion

A beauty of Unix CLI tooling is that is allows to excercise an environment as a REPL of some programming language. The greatest thing is that it makes sense to apply some recursion which in some cases leads to incredibly elegant solutions.

Let's consider a test executor that can take a file name and run a test by its name. This script has 2 parameters, `test-file` and `test-name`. 

```console
$ chore run wrk test test-file=/repos/project/test/files_test.py test-name XXX
```

Quite noisy and invonvenient to type. What if your CI gives an output of `test/files_test.py:XXX` as a test identifier? Can we implement a script that will do something about that? Sure

```
$ cat ~/.config/chore/wrk/test
#!/bin/bash
set -eu -o pipefail

if [[ $# -eq 1  ]]; then
  IFS=":" read test_file test_name <<< "$@"
  exec $CHORE_SELF "test-file=$test_file" "test-name=$test-name" 
fi

...
```

So, if we see a single argument, we split it by colon and push chunks as a parameters to self. This variable contains a command line that executes this scripts with all flags but no positional arguments.

So, for

```console
$ chore run wrk test +d py=3
```

`CHORE_SELF` will probably be `/home/user/.config/chore/wrk/test +d py=3`

So, you can append key-values, replace them, amend flags etc. This could help you to make a simpler interfaces where chore can be quite verbose.

## Script configuration

## Application configuration

## Secret vault

## Environment variables