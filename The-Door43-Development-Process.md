Document Status: [**Draft**|Proposal|Accepted]

## Github Configuration

1. Fork the repository into your own Github account.
2. Clone the main repository to your computer.
3. Configure your git client to use Git-Flow for this repository, at least master, develop and feature branches. Instructions for setting up Git-Flow using SmartGit are [here](https://blogs.endjin.com/2015/01/using-smartgit-to-follow-the-gitflow-branching-and-workflow-model/). If you prefer SourceTree, there is a tutorial [here](https://blog.sourcetreeapp.com/2012/08/01/smart-branching-with-sourcetree-and-git-flow/).
4. Add your forked copy of the repository as another remote. Name it “myfork.”
5. Create a feature branch locally from origin/develop. Name it the same as the Github issue (i.e. “Issue-134”).

## Development Workflow

1. Write at least one unit test that fails, but that would pass if you had already completed the task. For a new feature this will verify your code implements all the requirements for the feature. If the task is a bug fix, make sure the tests fail for the right reason (because of the bug) and when you have finish the task they will prove you actually fixed the bug.
2. Write code to implement the feature or fix the bug.
3. Run all the unit tests. Write more if you discover a new scenario that should be tested.
4. If you find another bug/problem, write up a separate issue for it. Do not add it to your current task.
5. If tests that were passing before you started the task are now failing, figure out why and fix them. If a test is now wrong because of the changes you made, fix the test. If you broke something in the code, fix it. All tests must be passing locally before you submit a pull request.
