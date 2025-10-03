
# PR Workflow (Solo-friendly)

1) Create a branch
```
git checkout -b week-01-day-1
```

2) Commit small and often
```
git add .
git commit -m "W1D1: build navbar and hero"
```

3) Push and open PR
```
git push -u origin week-01-day-1
```
Open GitHub → compare & pull request → fill the template.

4) Review your own code
- Read the diff like a reviewer.
- Add screenshots/GIF in the PR if UI changes.

5) Merge with **Squash and merge**
- One commit per PR on `main` keeps history clean.

6) Tag weekly milestones
```
git tag v0.1-week-01
git push origin v0.1-week-01
```
