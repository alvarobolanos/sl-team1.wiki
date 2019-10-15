# Before You Start and Once Done.

You'll need to [install Git](https://github.com/alvarobolanos/sl-team1/wiki/Git) on your computer.

Once you are done learning about Github in this section, carry on to the [Microsoft Visual Studio Code section](https://github.com/alvarobolanos/sl-team1/wiki/Microsoft-Visual-Studio-Code)

# Code.

Our code lives here.

The top section shows our commits, 

[[/images/code.png]]

provides a way of clonning or downloading the repository,

[[/images/clone.png]]

allows you to uploade files as if committing for your IDE:

[[/images/uploadfiles.png]]

and also lets you change between branches.

[[/images/branches.png]]

In Microsoft Visual Studio code you may visualize our branches and commits using the [Git History extension](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory).

Once installed you may:

* Use (CTRL + Shift + P) or (⌘ + Shift + P) to enter the command palette. Enter the command: *_git log_*

[[/images/gitlog_commandpalette.png]]

* Or click the Git symbol at the top right of the Microsoft Visual Studio Code.

[[/images/gitlog_icon.png]]

A new tab will open letting you see a visual representation of what's been pushed to the repository.

[[/images/gitlog.png]]

Notice that there was a deviation from the main line to the left (that's the master branch) on October 12 at 7:20PM. 

Here's what happened:

1. There was a commit to branch (which no longer exists) different from the master branch and that's why there is this vivid orange deviation. 
1. On that branch, the _.gitignore_ file was modified, a new commit and push to this new branch (not the master one) was made.
1. All the work committed and pushed to the no-longer-existing-branch was __merged__ into the master branch on October 12 at 8:09PM.

More details about how to carry out this type of processes in the [Workflow section](https://github.com/alvarobolanos/sl-team1/wiki/Workflow).

# Issues and Projects.

Along with the Projects section, they drive the "Project Management" organization that GitHub would like people to use. This is because it would not require people to constantly change context. This means making people's life easier and saving them time.

For our purposes, the issues and projects sections are a great tool because they will help us to:

* Divide the work.
* Ensuring that everyone participates.
* Have a visual representation of the stage of our work.
* Achieve better collaboration to complete the work based on visibility.

All of this benefits come from appropriate use of the tool.

## How to Use Issues.

Anyone can create and assign an issue. Think of issues as a to do list item.

[[/images/issues.png]]

To create one, click on the **_New Issue_** at the top right of the screen.

[[/images/issue_create.png]]

> ### Pro-Tips
> * Give a short and descriptive title.
> * Provide relevant information to the assignee in the description part.
> * Assign the issue.
> * Assign the issue to a project.
> * No need to select a label or milestone yet.

The goal is to move the issues between the different columns as the work progresses within the project:

<dl>
	<dt>To do</dt>
		<dd>Is a task that has been defined but no work has started yet.</dd>
	<dt>In Progress</dt>
		<dd>Work on the issue has started.</dd>
	<dt>Review in Progress</dt>
		<dd>A Pull Request has been made. Continue reading for more details in the next section.</dd>
	<dt>Reviewer Approved</dt>
		<dd>Another collaborator has reviewed and approved the work. If not approved, the issue should be returned to the In Progress column.</dd>
	<dt>Done</dt>
		<dd>The issue has passed the Reviewer Approved stage and is now ready to be merged into the master branch.</dd>
</dl>

## How to use the Projects.

Issues live in projects once they are assigned to a project.

[[/images/projects.png]]

In our case the ongoing project that's due for October 26 of 2019 is the HTML and CSS portion of the code. No scripting involved. Hence the active projecet is called: **_HTML and CSS_**.

[[/images/project_htmlandcss.png]]

Within the projects page you may edit some details of an issue by clicking on it. You will see this pane sliding from the right.

[[/images/projects_manageissue.png]]

You can also keep up with the latest developments in the project by clicking the **_Menu_** button at the top right of the screen. A feed pane will slide from the right.

[[/images/projects_menu.png]]

# Pull Request.

# Wiki.

A place to jointly document our efforts. You may post in here documentation about the use of the tools as well as information on the page that you've developed that you deem worthy of documenting. Mostly though, remember that your code should be self documenting.

# Security.

# Insights.

# Settings.