Corrected Workflow:

Stash or Commit Changes:

Stash (Recommended for Temporary Changes):

If you want to temporarily save your changes and continue working on them later, use git stash.
Bash

  git stash
If you want to save the unstaged changes as well use:
Bash

git stash -u
Commit (Recommended for Permanent Changes):

If your changes are ready to be committed, stage them and commit them.
Bash

  git add . # Or git add <files>
  git commit -m "Your commit message"
Pull and Rebase:

Now that your working directory is clean, you can pull and rebase.
Bash

  git pull origin main --rebase
Resolve Conflicts (if any):

If there are conflicts, resolve them, stage the resolved files, and continue the rebase.
Bash

  # Resolve conflicts in your editor
  git add <conflicted-files>
  git rebase --continue
Pop Stash (if you stashed):

If you stashed your changes earlier, you can now reapply them.
Bash

  git stash pop
If you have more than one stash, use git stash list to see the list of stashes, and then use git stash pop stash@{n} to pop a specific stash.
Push to origin/feature/notes_4:

Push your rebased branch to the remote repository.
Bash

  git push origin feature/notes_4 --force-with-lease
Create a Pull Request/Merge Request:

Create a pull request from feature/notes_4 into main.
Code Review and Merge:

Follow the code review and merge process.