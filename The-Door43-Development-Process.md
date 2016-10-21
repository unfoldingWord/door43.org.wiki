Document Status: [**Draft**|Proposal|Accepted]

## Github Configuration

1. Fork the repository into your own Github account.
2. Clone the main repository, not your fork, to your computer.
3. Configure your git client to `autocrlf`. Instructions can be found [here](https://help.github.com/articles/dealing-with-line-endings/). All files should be pushed to Github with Unix line endings (`LF`, not `CRLF`).
3. Configure your git client to use Git-Flow for this repository, at least master, develop and feature branches. Instructions for setting up Git-Flow using SmartGit are [here](https://blogs.endjin.com/2015/01/using-smartgit-to-follow-the-gitflow-branching-and-workflow-model/). If you prefer SourceTree, there is a tutorial [here](https://blog.sourcetreeapp.com/2012/08/01/smart-branching-with-sourcetree-and-git-flow/).
4. Add your forked copy of the repository as another remote. Name it “myfork.”
5. Create a feature branch locally from origin/develop. Name it the same as the Github issue (i.e. “Issue-134”).

This is an example of what it might look like if you are using the git cli:

    git clone git@github.com:unfoldingWord-dev/door43.org.git ~/Projects/door43.org
    git config --global core.autocrlf true
    git remote add myfork git@github.com:phillip-hopper/door43.org.git
    git branch --no-track feature/Issue-134 refs/heads/develop
    git checkout feature/Issue-134
    git push -u myfork feature/Issue-134:feature/Issue-134

## Development Workflow

1. Write at least one unit test that fails, but that would pass if you had already completed the task. For a new feature this will verify your code implements all the requirements for the feature. If the task is a bug fix, make sure the tests fail for the right reason (because of the bug) and when you have finished the task they will prove you actually fixed the bug.
2. Write code to implement the feature or fix the bug.
3. Run all the unit tests. Write more if you discover a new scenario that should be tested.
4. If you find another bug/problem, write up a separate issue for it. Do not add it to your current task.
5. If tests that were passing before you started the task are now failing, figure out why and fix them. If a test is now wrong because of the changes you made, fix the test. If you broke something in the code, fix it. All tests must be passing locally before you submit a pull request.

## Before Submitting a Pull Request

1. Make sure all tests are passing
2. Review your code changes:

    1. Do not commit any files that have only white-space changes, unless the task was to fix white-space.
    2. Do not make unnecessary white-space changes, it just makes the code review more difficult.
    3. Add appropriate comments to the code to help the reviewers understand why you made the changes and what you are trying to accomplish.
    4. Make sure white-space is consistent, do not mix tabs and spaces in the same file. All new development will use spaces to indent. The only time it is acceptable to use tabs if when modifying a legacy file that already uses tabs.
    5. Remove white-space from the end of lines.
    6. Remove unused includes.

3. Commit your changes. The first line of the commit message will become the title of the pull request. It should contain a short description and needs to be less than 50 characters. Following that, leave one blank line and then include a more detailed description, including a link to the Github issue. This is an example:
    ```
    Fix 404 error on door43.org home page

    There is a 404 error being displayed when anyone navigates to the door43.org home page.

    Issue unfoldingword-dev/door43.org#134
    ```
4. If you have several commits in the pull request, consider squashing them into just one (also called “interactive rebase”). This will make it cleaner for the reviewers. A good description of how to do this can be found [here](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html). This is normally easier to do this using a shell command than trying to do it with a GUI tool.
5. Push your changes to the “myfork” remote. Almost all code changes in the main repository should be made using reviewed pull requests, not by pushing directly to origin. There are some times when changes must be made directly in origin, but they are the exception.
6. Create a pull request from your feature branch into the origin/develop branch, NOT master.
7. After the code has been reviewed by at least one other developer, address all comments made by the reviewers. Using Reviewable.io will help keep track of what has been reviewed and responded to.
8. When all reviewers give the “thumbs up” and you are satisfied, merge your pull request or ask someone else to merge it if you don’t have permission.
9. Optional: delete the feature branch from your fork so it doesn’t become messy and confusing.
