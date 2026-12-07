# Live Demo 5: Safe Team Undo with `git revert` (Slide 37)

Walkthrough for undoing a bad commit already pushed to `main`:

```bash
git log --oneline
git revert <bad-hash>
git push origin main
git log --oneline
```

`git revert` adds a new undo commit while keeping full shared history intact.
