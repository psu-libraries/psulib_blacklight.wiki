# Collaborating on Git

This document is a fork of the <a href="https://staff.libraries.psu.edu/i-tech/daws/git-flow-collaborating-git-and-drupal">DAWS git flow documentation</a> with minor edits/changes to it. 

We're using a variation of the <a href="https://jeffkreeftmeijer.com/git-flow/">git flow</a> to work collaboratively. We have two main branches:
*  `develop` – Main development branch.
*  `master` – Main stable branch. (i.e., `HEAD` is currently deployed to the production environment)  
    *Note: No commits should be made directly to master, and commits should only be merged from develop after being reviewed.*

All other branches are temporary and can be deleted when merged. These branches may include:

##  Feature branches

Basically the idea is to create a version of the `develop` branch that has your feature commits in it.
If you're working on an issue in GitLab, then you can just create a new branch from the GitLab issue page itself and use that to do your work. Make sure to change 'Create From' to `develop` so you are branching off of the `develop` branch.  

You can also create a feature branch using the command line. To do this you need to get the latest version of the `origin/develop` branch and then branch off of it, so here are the steps:

1.  Your working tree should be clean, i.e., no "uncommitted changes" so either stash your changes or discard them.
1.  `$ git fetch --all` (technically you only really need to do this the first time you checkout `origin/develop`)
1.  `$ git checkout origin`
1.  `$ git pull origin develop`
1.  `$ git checkout -b <#issuenumber-name-of-feature-or-issue>`.   
    Use `#123-issue-title` format for branch names.
1.  Make changes to your code
1.  `$ git add` (any changed files you want to stage for your commit)
1.  `$ git commit -m "closes #issue_number, your comment, mention @user_name"` (note: write a commit message like you would the body of a brief email to the team about the change)
1.  `$ git push origin <name-of-feature-or-issue>`
1.  Create a [Pull Request](https://help.github.com/articles/creating-a-pull-request) via Github. Note to put the standard GitHub text _"closes #42"_ in the title of the pull request. This lets GitHub know that the pull request should close your issue when it is successfully merged. You can also reference issues across different repos for the same effect like _"closes owner/repo#123"_. Also check [waffle.io's recommended workflow using PRs](https://help.waffle.io/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking).
1.  Banu (backup Charlie) merges to `develop`, tests it out, merges to `master`, closes Pull Request, close Issue.


*Important: Please keep pull requests (i.e., the code you are requesting to be merged into the code base) BRIEF. The more complex your merge request is the more likely the Lead Developer will be forced to reject it. If it does involve a lot of complexity, please let the Lead Developer know ahead of time while you're building.*

## Tagged release branches (tbd)


## Hotfix branches (tbd)


## Other useful git commands

<table border=1 cellpadding=1 cellspacing=1>
	<tbody>
		<tr>
			<td><pre><code>git status</code><pre></td>
			<td>Shows:  
                <ul>
                    <li>what's untracked and not in your gitignore</li>
                    <li>what's tracked and changed but not staged</li>
                    <li>tracked and changed and staged</li>
                </ul>
                Along with other important information about the current state of your repository
			</td>
		</tr>
		<tr>
			<td><pre><code>git diff<pre><code></td>
			<td>Shows difference between what your code was at the latest commit and now. Can be used to diff against remote branches too, really any commit by hash reference</td>
		</tr>
		<tr>
			<td><pre><code>git log<pre><code></td>
			<td>Provides a log of the latest changes, this is more powerful than it seems. There are many options for display.</td>
		</tr>
		<tr>
			<td><pre><code>git fetch --all<pre><code></td>
			<td>Find out what's changed on remote.</td>
		</tr>
		<tr>
			<td>the `stat` flag</td>
			<td>When diffing or looking at a log, pass the stat flag to see a summary of changes by file. Good for a quick idea of what's been changed.</td>
		</tr>
	</tbody>
</table>

Lastly, a graphical interface for managing git repos can be very handy, we use <a href="https://www.sourcetreeapp.com/">SourceTree.
