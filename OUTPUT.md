Yashwanth@Yashu UCRT64 ~
$ mkdir Exp4

Yashwanth@Yashu UCRT64 ~
$ cd Exp4

Yashwanth@Yashu UCRT64 ~/Exp4
$ git init
Initialized empty Git repository in C:/Users/Yashwanth/Exp4/.git/

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git config user.name "Yashwanth"

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git config user.email "yashwantkcyashu@gmail.com"

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git remote add origin https://github.com/yashwantkc/Exp4.git

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git remote -v
origin  https://github.com/yashwantkc/Exp4.git (fetch)
origin  https://github.com/yashwantkc/Exp4.git (push)

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git branch

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ echo "GitHub Experiment" > file.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git add file.txt
warning: in the working copy of 'file.txt', LF will be replaced by CRLF the next time Git touches it

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git commit -m "Add file"
[main (root-commit) f2e7118] Add file
 1 file changed, 1 insertion(+)
 create mode 100644 file.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git push -u origin main
info: please complete authentication in your browser...
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 232 bytes | 232.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/yashwantkc/Exp4.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git fetch origin

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git pull origin main
From https://github.com/yashwantkc/Exp4
 * branch            main       -> FETCH_HEAD
Already up to date.

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git switch -c development
Switched to a new branch 'development'

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ echo "Development work" > dev.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ git add dev.txt
warning: in the working copy of 'dev.txt', LF will be replaced by CRLF the next time Git touches it

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ git commit -m "Add development file"
[development fa3a10e] Add development file
 1 file changed, 1 insertion(+)
 create mode 100644 dev.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ git push -u origin development
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 299 bytes | 299.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'development' on GitHub by visiting:
remote:      https://github.com/yashwantkc/Exp4/pull/new/development
remote:
To https://github.com/yashwantkc/Exp4.git
 * [new branch]      development -> development
branch 'development' set up to track 'origin/development'.

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ git branch -vv
* development fa3a10e [origin/development] Add development file
  main        f2e7118 [origin/main] Add file

Yashwanth@Yashu UCRT64 ~/Exp4 (development)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

Yashwanth@Yashu UCRT64 ~/Exp4 (main)
$ git switch -c feature-login
Switched to a new branch 'feature-login'

Yashwanth@Yashu UCRT64 ~/Exp4 (feature-login)
$ echo "Login Feature" > login.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (feature-login)
$ git add login.txt
warning: in the working copy of 'login.txt', LF will be replaced by CRLF the next time Git touches it

Yashwanth@Yashu UCRT64 ~/Exp4 (feature-login)
$ git commit -m "Add login feature"
[feature-login 24b9b09] Add login feature
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt

Yashwanth@Yashu UCRT64 ~/Exp4 (feature-login)
$ git push -u origin feature-login
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 293 bytes | 293.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'feature-login' on GitHub by visiting:
remote:      https://github.com/yashwantkc/Exp4/pull/new/feature-login
remote:
To https://github.com/yashwantkc/Exp4.git
 * [new branch]      feature-login -> feature-login
branch 'feature-login' set up to track 'origin/feature-login'.

Yashwanth@Yashu UCRT64 ~/Exp4 (feature-login)
$ git branch -r
  origin/HEAD -> origin/main
  origin/development
  origin/feature-login
  origin/main
