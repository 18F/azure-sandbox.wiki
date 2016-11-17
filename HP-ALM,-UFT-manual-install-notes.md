# HP ALM
(Also known as HP Quality Center)

## Ref

```
Host : 912-d
SQL  : 915-d
$PWD = (i used the same one for everything related to this install)
```

## Steps

### Jumpbox2


SqlServerManagementStudio(SSMS) is installed on Jumpbox2.

If we use Windows Auth for SQL, the **same** user has to be a local admin, and that user must be used to run the ALM installer.  I couldn't make this combo work, so I used SQL Auth instead of Windows Auth for SQL:

- Launch SSMS as a SQL `sysadmin` (I happen to be one) and connect to 915
- Security -> Logins and create new user `hpalm` / `$PWD`
- Properties for the new user and add `sysadmin`


### HP ALM

RD into 912 **as CAZGDSO912-D\Constantine**, which is a _local_ administrator.  This is required.

- HP ALM Installer is probalby in `D:`
- Launch the ALM installer, it mounts as a CD Drive. Run `setup` and choose `ALM Platform (Windows)` then take a walk.
- Install is a WIZARD!  Use all default settings except:
	- on "License Key" screen, "Use evaluation key"
	- on "Database Server" select `MS-SQL (SQL Auth)`.  Host: `...915-D`. DB port: `1433`. User: `hpalm`. Pw: `$PWD`
	- on "Site Admin Database Schema" use `$PWD`
	- on "Security" screen, use `$PWD` for both passwords
	- on "Site Administrator User": `hpalmadmin` / `$PWD`
	- on "HP ALM Service" LEAVE IT BLANK
	- on "Mail Server" click None
	
	
Now, _something_ is running on `http://localhost:8080/qcbin`
Hmm, ALM only supports ie 10/11, but our IEs are too locked down to install all of the browser-addons that it uses.


# HP UFT

## Ref

```
Host : 913-d
```

### Requirements

At least they are installed automatically.

- Microsoft Access 2010
- C++ Runtime components

## Steps

- used all default values for installer
- no real snags, this went pretty quick.



1. log in as me
2. launch to mount installer
3. right click, run `setup` as administrator.
