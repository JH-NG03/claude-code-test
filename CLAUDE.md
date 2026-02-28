# Claude Instructions

## Git & GitHub Workflow

After completing any meaningful work (new features, bug fixes, significant changes), always:

1. **Save** - Make sure all file changes are written to disk
2. **Stage** - Add the relevant changed files with `git add`
3. **Commit** - Create a commit with a clear, descriptive message
4. **Push** - Push the commit to GitHub with `git push`

Do not wait until the end of a session to commit. Commit frequently at logical checkpoints.

If the repository has not been initialized yet, remind the user to:
- Run `git init`
- Create a GitHub repository
- Link it with `git remote add origin <url>`
- Push with `git push -u origin main`
