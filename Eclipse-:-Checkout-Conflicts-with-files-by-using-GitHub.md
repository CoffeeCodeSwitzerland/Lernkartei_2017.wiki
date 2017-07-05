## Whats about ?
If more than one person make changes in the same file and at the same time Eclipse will report a problem that a problem has occured. Below is a short way to handle this error.

1. If there are unstaged files you have to commit and push them. Usually eclipse will show that the files have been rejected, because this error is based on the fact that you can't push something if you didn't pulled before.
2. How I've announced you have to pull now from the repo. In the affected file/s show/s bigger differents between the local and the remote repo eclipse may be shown and will write many equal sign. You have simple to remove them. You should look too if the progress deleted code snippets wich has been written before the pull-request.
3. Now inasmuch you make these things a push-request should be performed without problems.

***
You find more information about the meaning from the special git-symbols which eclipse are using at the following
[Page](https://wiki.eclipse.org/EGit/User_Guide/State)
>_This entry was created at the 05.07.2017 17:48_