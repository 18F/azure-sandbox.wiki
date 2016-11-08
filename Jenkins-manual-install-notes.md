# Jenkins M/S Setup Notes

## Jumpbox

- In MS RemoteDesktop: Edit -> Redirection and add `azure-sandbox` project path
	- **Note:** if remote mount stops working, log out/in of the jumpbox.
- Copy local project to jumpbox.  (Mounting the remote folder as a drive doesn't work well.)

```
Robocopy.exe \\TSCLIENT\azure-sandbox ./azure-sandbox /e
```

- **Launch PS as Administrator** and copy certs for internet:

```
Import-Certificate -CertStoreLocation Cert:\LocalMachine\Root C:\Users\$me\azure-sandbox\dsc\jenkins\godaddy2.pem
Import-Certificate -CertStoreLocation Cert:\LocalMachine\Root C:\Users\$me\azure-sandbox\dsc\jenkins\comodo_ecc.pem

 #github
Import-Certificate -CertStoreLocation Cert:\LocalMachine\Root C:\Users\$me\azure-sandbox\dsc\jenkins\DigiCertHighAssuranceEVRootCA.crt

ls Cert:\Localmachine\Root  # Verify
```
-  Install [Chocolatey](https://chocolatey.org): `iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex`
-  Fix IE: ServerManager -> Local Server -> "IE Enhanced Security Configuration" = "Off"
- Choco install things if you'd like:

```
 # ALWAYS be Administrator when choco-ing
choco install visualstudiocode  #light(ish)weight editor
 #choco install googlechrome      # sorry, no worky, must copy installer to jumpbox.
choco install xmlnotepad        # v. useful.
choco install git
choco install ruby
```


## Jenkins

**Re: Git Auth**
For auth to/from TFS/Git, I had to add my own credentials to Jenkins.
I also had to change some git configs in order for this auth to work:

```
git config --global --unset credential.helper
git config --system --unset credential.helper
```

I think that eventually, Jenkins will have its own user for auth-ing w/ Git.  Hopefully we can have Jenkins master/slaves run as this user so we don't have to input creds into Jenkins forms.

### Master

Note: IE does _not_ work to initially configure Jenkins.  I used Chrome.

Jenkins master is already [installed via Choco](https://chocolatey.org/packages/jenkins), leaving it installed as-is. Manual configuration notes:

- Install certs as described above
- From Jumpbox / Chrome, load `http://$jenkins-master-name:8080/login`
- From Jumpbox, RemoteDesktop into Jenkins Master and get the password as Jenkins instructs.
- Unlock Jenkins from Jumpbox and "Install Suggested Plugins"
- Create first Admin User
- Manage Jenkins -> Configure Global Security, specify `TCP port for JNLP agents`. use `Random` port.
- Mange Jenkins -> Manage Nodes, add new slave node using "Launch agent via Java Web Start"


Helpful commands:

```
$JenkinsHome = "C:\Program Files (x86)\Jenkins"
cd $JenkinsHome

./jenkins.exe stop
./jenkins.exe start
./jenkins.exe restart
./jenkins.exe status
```


### Slaves

- RD from Jumpbox to Slave, **Mount Jumpbox C:\ drive through RD**
- Install and launch Chrome (grab installer on JB)
- Install certs as described above
- Manually install Java (installer on JB)(https://java.com/en/download/manual.jsp)
- Browse to Master:8080
- Manage nodes, and click on this node.
- Click the orange "Launch" button, save and run the JNLP file.
- **2xCheck Assumption:** This adds `C:\Jenkins` which contains `slave.exe` and related config
- Get Admin PS and set slave to run as a service: `sc.exe create "JenkinsSlave" start= auto binPath= "C:\Jenkins\jenkins-slave.exe" DisplayName= "JenkinsSlave"`
- Start the service: `sc.exe start JenkinsSlave`

Helpful commands:

```
sc.exe stop JennkinsSlave
sc.exe start JenkinsSlave
```

### Jenkins / TFS(Git) Integration

It's not yet clear the best way to integrate TFS/Jenkins; i.e. automatically build on new branches, pull requests, merges, etc.  Both in terms of tech used as well as compliance.

**What we're doing now:**
- username/password store in Jenkins used to access TFS on our behalf
- ~Polling every minute for new changes on the repo instead of listening for events.~
- Using TFS -> Jenkins Hooks to build things

**What we might do instead:**
- Use ActiveDirectory for auth
- TFS Jenkins Plugin for auto-building PRs, badging projects in TFS, etc isn't working (yet?)
- ~TFS Git Hook setup seems like it could target Jenkins but didn't seem to work (yet?)~


### Ruby Project Setup
We can build ruby projects (still not native extensions) with this:

```
 #rubygems
Import-Certificate -CertStoreLocation Cert:\LocalMachine\Root C:\Users\$me\azure-sandbox\dsc\jenkins\GlobalSignRootCA.pem

 # This certificate must also be moved to rubygems cert location
cp C:\Users\$me\azure-sandbox\dsc\jenkins\GlobalSignRootCA.pem C:\tools\ruby23\lib\ruby\2.3.0\rubygems\ssl_certs

choco install git
choco install ruby
choco install ruby2.devkit
```

### .NET Project Setup

Install `.NET Core SDK` from [https://github.com/dotnet/cli#new-to-net-cli](https://github.com/dotnet/cli#new-to-net-cli)
... haven't made this work yet.


### Notes

- Todo: Oracle JRE is evidently no good. `choco install javaruntime` downloads from `javadl.oracle.com`.
- Note: `choco install dotnet4.5` "Already installed", might have to be included in automated config.
- Todo: How do `jre8` vs `javaruntime` choco packages stack up?



