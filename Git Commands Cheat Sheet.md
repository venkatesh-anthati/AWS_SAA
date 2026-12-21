# Git Commands – Beginner Notes

## 1. Basic Repository Navigation

| Command | What it does | Why I used it |
|---|---|---|
| `pwd` | Displays the current working directory. | To confirm that I am inside my AWS SAA repository. |
| `ls` | Lists files and folders. | To check my Markdown notes and repository files. |
| `ls -l` | Displays files with additional details, such as size and permissions. | To verify that my EC2 file was created. |
| `tail -n 20 filename.md` | Displays the last 20 lines of a file. | To verify that additional notes were appended. |

## 2. Git Repository Status

| Command | What it does | Why I used it |
|---|---|---|
| `git status` | Displays the current branch and working tree status. | To check modified, staged, and untracked files. |
| `git remote -v` | Displays configured remote repositories. | To verify that my local repository is connected to GitHub. |

## 3. Creating and Renaming Files

| Command | What it does | Why I used it |
|---|---|---|
| `mv oldname newname` | Renames or moves a file. | To rename `EC2` to `EC2 – Elastic Compute Cloud.md`. |
| `cat filename.md` | Displays file contents. | To read a Markdown file in the terminal. |
| `cat > filename.md` | Creates or overwrites a file with new content. | To write content into a file. Be careful: it replaces existing content. |
| `cat >> filename.md` | Appends content to an existing file. | To add new notes without deleting existing content. |
| `cat source.md >> destination.md` | Appends the source file's contents to the destination file. | To combine my EC2 Associate-level notes with my existing EC2 document. |
| `rm filename.md` | Deletes a file. | To remove the temporary additional file after verifying its contents were appended. |

## 4. Git Staging Commands

| Command | What it does | Why I used it |
|---|---|---|
| `git add filename.md` | Stages a specific file. | To prepare my updated EC2 notes for committing. |
| `git add -- "filename with spaces.md"` | Stages a file with spaces or special characters in its name. | To safely stage my EC2 Markdown file. |
| `git diff --cached` | Displays changes currently staged for commit. | To review the content before committing. |

## 5. Git Commit Commands

| Command | What it does | Why I used it |
|---|---|---|
| `git commit -m "message"` | Saves staged changes as a local commit with a message. | To record my EC2 learning notes in Git history. |

Example:

`git commit -m "Add EC2 learning notes"`

## 6. GitHub Commands

| Command | What it does | Why I used it |
|---|---|---|
| `git push origin main` | Pushes local commits to the remote `main` branch. | To upload my committed AWS notes to GitHub. |

## 7. Git File Status – Important Concepts

| Status | Meaning |
|---|---|
| Untracked | A new file Git is not tracking yet. |
| Modified | An existing tracked file has been changed. |
| Staged | Changes are selected and ready for commit. |
| Committed | Changes have been saved in local Git history. |
| Pushed | Commits have been uploaded to GitHub. |

## 8. My Git Workflow

This is the workflow I followed while updating my EC2 notes:

```bash
# 1. Check my current location
pwd

# 2. List repository files
ls

# 3. Check Git status
git status

# 4. Append additional notes to existing EC2 file
cat "EC2 – Associate level.md" >> "EC2 – Elastic Compute Cloud.md"

# 5. Verify appended content
tail -n 40 "EC2 – Elastic Compute Cloud.md"

# 6. Stage the updated file
git add -- "EC2 – Elastic Compute Cloud.md"

# 7. Review staged changes
git diff --cached

# 8. Commit the changes
git commit -m "Add EC2 associate level concepts"

# 9. Push changes to GitHub
git push origin main

# 10. Verify final status
git status
```

## 9. Important Git Concepts to Remember

- Git does not directly edit files. Commands such as `cat`, `mv`, and `rm` modify files through the terminal.
- `git add` stages changes; it does not upload them to GitHub.
- `git commit` saves changes locally.
- `git push` uploads committed changes to GitHub.
- Use `>` carefully because it overwrites existing content.
- Use `>>` when you want to append content.
- Always check `git status` before committing.
- Review staged changes using `git diff --cached`.

**My learning goal:** Use Git and GitHub to maintain my AWS Solutions Architect Associate study notes while developing practical version-control skills.
