# Live Demo 4: Merge Conflict Example (Slide 33)

When `main` keeps:
```text
title = "MSP ASU"
```
and `fix-branch` edits line 1 to:
```text
title = "MSP Tech Club - ASU"
```
merging produces:
```text
<<<<<<< HEAD  (your current branch)
title = "MSP ASU"
=======
title = "MSP Tech Club - ASU"
>>>>>>> fix-branch
```
Keep the desired line, delete the conflict markers, then run `git add .` and `git commit`.
