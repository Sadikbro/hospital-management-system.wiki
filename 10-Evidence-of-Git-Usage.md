# 10. Evidence of Usage of Git

The project is in one GitHub repository. The team used a feature-branch workflow: `main` holds working code, each feature is built on its own branch, and changes reach `main` only through a reviewed pull request.

> Team: replace each placeholder with a screenshot from your repository and fill in the repository link.

Repository: **[insert GitHub repository URL]**

## 10.1 Branching strategy

| Branch | Purpose |
| --- | --- |
| `main` | Stable, tested code |
| `develop` (optional) | Integration of finished features before release |
| `feature/<module>-<feature>` | One branch per feature, e.g. `feature/clinical-diagnosis`, `feature/appointment-booking` |
| `fix/<short-name>` | Bug fixes, e.g. `fix/double-booking` |

Typical commands:

```bash
git checkout -b feature/clinical-prescription
git add .
git commit -m "feat(clinical): add prescription form with allergy check"
git push -u origin feature/clinical-prescription
# open a pull request on GitHub, get one approval, then merge
```

## 10.2 Screenshots

**[Insert screenshot 10.1: list of branches on GitHub (Code > Branches)]**

Figure 10.1 shows one branch per feature, named after the module.

**[Insert screenshot 10.2: commit history of main (git log --oneline --graph or GitHub Commits page)]**

Figure 10.2 shows regular commits from all four members with messages in the agreed format.

**[Insert screenshot 10.3: a merged pull request with review comments]**

Figure 10.3 shows a pull request reviewed and approved by a teammate before merging.

**[Insert screenshot 10.4: GitHub Insights > Contributors graph]**

Figure 10.4 shows each member's commits over the project period.

**[Insert screenshot 10.5: version history of one file (History or Blame view)]**

Figure 10.5 shows how a file changed over time and who changed each line.
