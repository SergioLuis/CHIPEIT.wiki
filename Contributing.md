These are the general guidelines for contributing to the CHIPEIT project. These guidelines can change at any time, and they do not cover the entire contributing workflow, so, when in doubt, feel free to ask.

## Language

English is the universal language for programming [[1](https://medium.com/@jennymandl/why-are-all-programming-languages-in-english-12b1312bada4)], so the main language of the repository is English. This means that the following must be written in English:

* Issues (body and title).
* Branch names.
* Commit messages.
* Code.
* Additional documentation (README pages, the Wiki, etc.).

Spanish is acceptable only under the following circumstances:

* You are writing documentation that is required for the _Tecnologías Multimedia e Interacción_ subject.
* You don't know how to properly express yourself in English, and you fear that trying to do so could lead to fatal misunderstandings.
    * But remember that a broken English is better than no English at all.

## The Wiki

Each time you contribute to the Wiki, please update the sidebar.

* If you added a document, add it to the sidebar.
* If you edited a document, update the sidebar.
* If you removed a document, remove it from the sidebar.

The sidebar must reflect the document title and its first-level sections. This is, the `h2` titles. A documents must not contain h1 titles.

If you need to add links to the document, you must use the IEEE citation style [[2](https://ieee-dataport.org/sites/default/files/analysis/27/IEEE%20Citation%20Guidelines.pdf)]. Take this Wiki as an example.

## Branches, commits, and pull requests

This repository follows the Gitflow workflow proposed by Vincent Driessen at nvie [[3](http://nvie.com/posts/a-successful-git-branching-model/)]. The TL;DR is this:

### Branches

We have two long-lived branches: `master` and `develop`. The other branches will be used to implement features, tasks and fixes.

* A task is something that will not be directly enjoyed by the user. For example, _implement the load instruction_.
* A feature is something that will be directly enjoyed by the user. For example, _implement quick save and restore_.

The name of the branch will start with a prefix to identify what kind of branch we are working on (`feature/`, `task/`, and `fix/`) followed by the identifier of the related issue on GitHub (for example: `feature/001`).

### Commits

Commits should include as little changes as possible. The rule of thumb is, _if you can't explain what you did in less than a sentence, you should split that commit into multiple commits_. Don't be afraid of having long branches with lots of commits: you are not billed per each one.

The commit message should start with a short sentence explaining **what** you did in that commit (50 characters or less) [[4](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message/)], and, if necessary, a message as long as you need (but concise!) to explain **why** you did it. If you wrote the changes that will go into a commit along with a peer, remember that you can use GitHub's co-authoring feature [[5](https://help.github.com/articles/creating-a-commit-with-multiple-authors/)].

If you use the command line, you should **NEVER** use the `-m <msg>` / `--message=<msg>` flags while committing changes [[4](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message/)]. If you use VIM to write the message, you will know exactly how long each line is, and what will and will not be correctly displayed when the commit is browsed online.

### Pull requests

The branch `master` only receives new commits through a pull-request from `develop`. The branch `develop` only receives new commits through a pull-request from `task/ABC`, `feature/ABC`, or `fix/ABC` branches.

A pull-request is approved, and then merged, by the assigned reviewer. The assigned reviewer is always different from the developer.

### Merges

When a branch is merged back, fast-forwarding **must** be disabled (`--no-ff`). The commit message should be (at least) populated with the log one-line descriptions of the merged commits (`--log`).

Once a branch is merged into `develop`, that branch **is not deleted**. Among other benefits, branches are used for traceability, so deleting a branch means deleting traceability. Deleting branches is a bad practice. Because branches are no more than lightweight references, Git can manage thousands of them without taking a hit in performance. If your desktop client can't deal with a few branches, that's your client's problem, not Git's problem.

## Coding conventions

Depending on the language you are programming at each moment, you should stick to one of the following coding conventions:

* Kotlin coding conventions [[6](https://kotlinlang.org/docs/reference/coding-conventions.html)]
* Google Java Style Guide [[7](https://google.github.io/styleguide/javaguide.html)]

But you can sometimes break the rules and don't follow the guidelines (if you have a good reason to do so).

The rest are specific coding conventions.
To reach agreement on some of them,
we had a heated argument that lasted approximately four hours.
It was such an extensive discussion that was necessary a break halfway.

Deviating from these will cause a passionate flame war. Please don't.

### Bitwise operators

Kotlin has no such thing (Ha!).

It allows implementing [infix functions](https://kotlinlang.org/docs/reference/functions.html#infix-notation),
which have a lower precedence order than arithmetic operators, type casts and the `rangeTo` operator.

For example, `and`, `or`, `shr` and `shl` are built-in infix operations, and this code:

`0x1C3D50DA shr 3 * 4 and 0xFFF`

Is the same as:

`0x1C3D50DA.shr(3 * 4).and(0xFFF)`

But NOT the same as:

`(0x1C3D50DA.shr(3) * 4).and(0xFFF)`

The rule is: don't use parentheses at all. Kotlin is like that for a good reason.

#### Shift operations

Do not directly pass multiplication results by parameter:
for clarity, write the complete expression (for example, a quantity multiplied by a size) instead.
Like this:

`0xF000 shr 3 * 4`

DON'T use something like this:

`0xF000 shr 12`

#### Decoding

If you need to extract some bits previously encoded inside a number,
use the shift operation before the `and` operation, like this:

```
var encoded = 0xA12B

var one = encoded shr 2 * 4 and 0xF
var two = encoded shr 1 * 4 and 0xF
println("$one and $two") // prints "1 and 2"
```

But NOT like this (note how the information is duplicated):

```
var encoded = 0xA12B

var one = encoded and 0xF00 shr 2 * 4
var two = encoded and 0x0F0 shr 1 * 4
println("$one and $two") // prints "1 and 2"
```

## Comments

If the code have comments, that pull request will be rejected by default. Code **must** be self-explanatory, and every comment is a failure in that endeavor. Two exceptions apply to this policy.

The first one is **documentation comments**, as cannot be avoided (and their purpose is totally different, so the code must remain self-explanatory).

The second one are necessary comments, which may be a myth like bigfoots (but in any case they are like bigfoots, because it's pretty clear that they are really difficult to spot).

When a programmer thinks a comment is necessary, will be probably his fault for being wrong. He just thought how to write self-explanatory code six times (instead of seven as he should). But for the sake of fiction, assuming he has done the job, he **must** justify it to convince the reviewer.

Such unicorn should describe "why" that code was written, no "what", no "how it works".

## Additional resources

[1] Mandl, J. _"Why are all programming languages in English?"_ (2016) - Medium [Online]. Available at: https://medium.com/@jennymandl/why-are-all-programming-languages-in-english-12b1312bada4 [Accessed: 05-Mar-2018]

[2] _"How to Cite References: IEEE Documentation Style"_ - IEEE [Online]. Available at: https://ieee-dataport.org/sites/default/files/analysis/27/IEEE%20Citation%20Guidelines.pdf [Accessed: 05-Mar-2018]

[3] Driessen, V. _"A successfull Git branching model"_ (2010) - nvie [Online]. Available at: http://nvie.com/posts/a-successful-git-branching-model/ [Accessed: 05-Mar-2018]

[4] Thompson, C. _"5 Useful Tips For A Better Commit Message"_ (2015) - Giant Robots Smashing Into Other Giant Robots [Online]. Available at: https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message/ [Accessed: 05-Mar-2018]

[5] _"Creating a commit with multiple authors"_ (2018) - GitHub Help [Online]. Available at: https://help.github.com/articles/creating-a-commit-with-multiple-authors/ [Accessed: 05-Mar-2018]

[6] _"Coding Conventions"_ - Kotlin [Online]. Available at: https://kotlinlang.org/docs/reference/coding-conventions.html [Accessed: 05-Mar-2018]

[7] _"Google Java Style Guide"_ - Google Style Guides [Online]. Available at: https://google.github.io/styleguide/javaguide.html [Accessed: 05-Mar-2018]