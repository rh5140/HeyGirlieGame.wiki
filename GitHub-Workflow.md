# Branches

Work in branches, and make a new branch for each feature. The GitHub documentation [About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) provides a good explanation of how branching works.

# Commits and pushing to remote

A commit is a snapshot of the current state of the project, and with each commit you make, write commit messages such that someone other than you (or your future self) will be able to understand it. Feel free to make commits as often as needed, and err towards too many rather than too few

Once you're ready to push your commits to the remote, make sure to pull any changes first. 

# Code review
Conditions for approving PRs
- Code is clear and understandable
- Code/implementation performs as expected
- Code compiles (test in the Unity editor)

Request changes if there are any issues!

Two people must approve a PR before it is merged.

# Resolving merge conflicts

How the merge conflict is handled depends on what is conflicting.

For example, if the issue is with a script, manually merge the code such that all of the intended changes are included without conflict. If you don't know how to do this, reference the GitHub documentation for [Resolving a merge conflict on GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-on-github).

If the issue is with an asset or scene, communicate with others who worked on the same asset/scene and determine which version is more "up to date." Some of the work may still be lost in the process and have to be redone. Changes involving TextMeshPro font assets can generally be ignored unless you're adding in special characters to the font (such as foreign language characters).

Note: This is not a comprehensive list of potential merge conflicts.