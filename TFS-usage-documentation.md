# Microsoft Team Foundation Server

Team Foundation Server (commonly abbreviated to TFS) provides **Source code management** ([Git](https://git-scm.com/)) and **Project/Team Management**, among other things.

## General Use

Going forward, `$HOST` is the hostname of the VM running TFS.

TFS is primarily a web-application. Access its landing page in your web browser at `http://$HOST:8080/tfs`
Teams and Projects are managed through the TFS administration site. Access it at `http://$HOST:8080/tfs/_admin`

## Collections

Collections are a group of projects.  Collections can help separate project concerns, but they increase management complexity.

To create a new Collection

1. Remote into `$HOST`
2. Launch the "Team Foundation Server Administration Console" program (`TFSMgmt.exe`) from the Start menu
3. Expand "Application Tier"
4. Click "Team Project Collections"
5. Click "Create Collection"

TFS comes with a "DefaultCollection" which we will use for the purposes of this document.

## Projects

Projects are managed on the collection administration page. Access it at `http://$HOST:8080/tfs/DefaultCollection/_admin`

To create a new project

1. Click "New team project"
2. Add project name and description
3. Change "Version Control" to "Git"
4. Click "Create project"

For the purposes of this document suppose we created a new project "TestProject"

The "Projects" list now contains "TestProject". Click it or navigate to `http://$HOST:8080/tfs/DefaultCollection/TestProject/_admin` to access the new project administration pages.

Access TestProject as a TFS user at `http://$HOST:8080/tfs/DefaultCollection/TestProject`.
Click the "Code" tab to see Git source control pages.

## Teams

Creating a new project automatically creates a default project team.
You can access teams on the Project administration page `http://$HOST:8080/tfs/DefaultCollection/TestProject/_admin`.

- Click "TestProject Team" to customize the default team.
- Click "New team" to create a new team.