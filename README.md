# Exp4: Operations on GitHub Repository

## Aim
To synchronize a local Git repository with GitHub, establish tracking branches and publish a new branch.

## Steps Performed

### Part A: Synchronize Local and Remote Repository
- Initialized local repo with `git init`
- Connected to remote using `git remote add origin`
- Committed and pushed files to GitHub

### Part B: Establish Tracking Branch
- Created `development` branch
- Pushed with `git push -u origin development`
- Verified tracking with `git branch -vv`

### Part C: Publish a New Branch
- Created `feature-login` branch
- Added `login.txt` and committed
- Pushed with `git push -u origin feature-login`

## Commands Used
| Command | Purpose |
|---------|---------|
| `git init` | Initialize local repository |
| `git remote add origin <url>` | Connect to GitHub |
| `git push -u origin <branch>` | Push and set tracking |
| `git branch -vv` | Show branches with tracking info |
| `git switch -c <branch>` | Create and switch to new branch |
| `git branch -r` | List remote branches |

## Files
| File | Branch | Purpose |
|------|--------|---------|
| `file.txt` | main | Initial file |
| `dev.txt` | development | Development test file |
| `login.txt` | feature-login | Login feature file |

## Result
- 3 branches created and synchronized: `main`, `development`, `feature-login`
- Tracking established for all branches
- Pull request created and merged successfully

## Author
Yashwant KC   
