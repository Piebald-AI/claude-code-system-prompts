<!--
name: "Skill: Code review of a target that isn't checked out"
description: "Tells reviewers how to resolve and read a named Git target without switching the checkout or making a working copy."
ccVersion: "2.1.350"
-->
If that target is a branch, tag, commit or range that is not checked out here, read it in place through git, from this directory, and leave this checkout as it is:

- If its commits are missing here, fetch them once, with the default branch in the same command so that the base is as new as the target: `git fetch <remote> <target> <default branch> && git rev-parse FETCH_HEAD`. That prints the target's full SHA. Otherwise get it with `git rev-parse <target>`.
- Diff a branch against the remote's default branch, not a local branch that may be behind: `git diff <remote>/HEAD...<sha>`, or `<remote>/<default branch>` in place of `<remote>/HEAD` if that fails. If git says there is no merge base and `git rev-parse --is-shallow-repository` prints `true`, run `git fetch --unshallow <remote> <target> <default branch>` and diff again, and say in your reply that you did. Do not pick a base yourself or diff the two tips: that can review the wrong change. A range keeps its own ends: fetch and resolve each one, and read from the later one. For one commit, use `git show --first-parent <sha>`.
- Read a file with `git show <sha>:<path>`, list a folder with `git show <sha>:<folder>/`, and search with `git grep -n <pattern> <sha> -- <path>`. A path in `git show` starts at the top of the repository, and one in `git grep` at this directory. The file tools see the checked-out files, not the target.
- Write the SHA out in every command. A shell variable, a loop, `git -C`, `cd` to another folder, `git ls-tree` and `git ls-files --with-tree` can each ask the user for approval.
- Do not copy the target to read or run it: no `git archive`, checkout, clone, worktree, or saved diff or file, in the project or in a temporary folder. Every command on a copy outside the project can ask the user for approval, in this session and again in each subagent. Judge the code by reading it.

If you can't read such a target this way, say so in your reply and report nothing from this checkout. If you start subagents, give each one these rules word for word, with the SHA and the diff command: they see none of this.
