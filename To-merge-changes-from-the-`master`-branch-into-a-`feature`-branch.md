To merge changes from the `master` branch into a `feature` branch, follow these steps:

1. **Switch to the feature branch:**
   ```sh
   git checkout feature-branch-name
   ```

2. **Fetch the latest changes from the remote repository:**
   ```sh
   git fetch origin
   ```

3. **Merge the `master` branch into the feature branch:**
   ```sh
   git merge origin/master
   ```

4. **Resolve any merge conflicts, if they arise.**

5. **Commit the merge, if there are any conflicts that were resolved:**
   ```sh
   git commit -m "Resolved conflicts while merging master into feature-branch-name"
   ```

6. **Push the updated feature branch to the remote repository:**
   ```sh
   git push origin feature-branch-name
   ```

Here’s a complete example:

```sh
git checkout feature-branch-name
git fetch origin
git merge origin/master
# Resolve conflicts if any
git commit -m "Resolved conflicts while merging master into feature-branch-name" # Only if there were conflicts to resolve
git push origin feature-branch-name
```

Make sure to replace `feature-branch-name` with the actual name of your feature branch.