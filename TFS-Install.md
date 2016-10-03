| Version | Requires |
| --- | --- |
| 2015 | SQL Server |

0. Launch Windows 2012 Server
1. Download TFS installer https://www.visualstudio.com/tfs/
2. Install Basic Server (for now, Full requires a separate SQL server)
3. It pretty much configures itself.

This install was easy.
This seems like it covers all important bases w.r.t. git projects, and should be a good replacement for github.

## New Team Project
Visit `http://tfs:8080/tfs/DefaultCollection/_admin` and click "New team project".  Select "Agile" and "Git".  I called it "TFS-test", this is the name for both the Project and the git repo.

You can also do this in VisualStudio, but don't do that.

## Command-line git
I don't understand git in the context of Visual Studio.

0. Install chocolatey, `choco install git`
1. `git clone http://tfs:8080/tfs/DefaultCollection/_git/TFS-test`
2. [x] Add, commit, push a README
3. [x] Push a new feature branch

This all works...

## Git Server
Sheesh, finally I found this dashboard: `http://tfs:8080/tfs/DefaultCollection/TFS-test/_dashboards`

Click 'CODE', or browse here: `http://tfs:8080/tfs/DefaultCollection/_git/TFS-test`.  This is the github-like site.

- [x] Checkout, Commit, Pull, Push, Branches
- [x] Pull requests with review, visual diff, online editor