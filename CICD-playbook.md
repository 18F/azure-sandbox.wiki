
- Why does anyone need to install Jenkins and the associated plugins? Should Jenkins be available as a service?


## Jenkins Server

Automation features we should implement:
- Jenkins
- Master/Slaves
- Plugins
- Roles
- Backup, Restoring, and Migration of Jobs in Jenkins
 -- should be replaced with repave, rebuild

## Per project configuration:
 
Version Control - Use Git 
- Jenkins will need to pull down the code (per 

Build and Configuration

Step 11:
> When a website is deployed on a remote server, the development team may need to changes some properties in the web.config file based on the environment that the application will be deployed into.  These configuration settings include: database connection strings, debugging options, email server information, web service endpoints, etc.  These steps will outline what is required in order to setup the various configuration files necessary for Jenkins to apply these changes for the deployment to the applicable environment.

This is dangerous, esp. since we're talking about DB connection strings (I think)
> NOTE:  Each environment will need to have one created so the team will have multiple such as “SYST.SetParameters.xml”, “ITE.SetParameters.xml”, etc.  The SetParameters.xml file is dynamically generated from your web application project file and any configuration files within your project

What is `SafeServiceDelete.bat script source code`?

## Deployments

- Databases...
- To IIS -- This step should be managed:
> 1.1	How to manage IIS remotely using Powershell script
> •	On the webserver that will host the website, open Powershell command console
> •	Run the following commands. This will enable execution of Powershell scripts from Jenkins server:
> o	Enable-PSRemoting
> o	Restart-service winrm –force
> o	Set-ExecutionPolicy –RemoteSigned


Hmm: 
> Build Flow plugin is designed to handle complex build workflows (aka build pipelines) as a dedicated entity in Jenkins. It enables users to define an upper level Flow item to manage job orchestration and link up rules, using a dedicated DSL.

Interesting:

> We will use EnvInject Plugin to read environment variables from a file before Jenkins job execution. With this approach, all environment specific configurations are centralized in one location. 


Good -- but why is it called "Manual promotion"?

> We will adhere to “Build once, deploy everywhere” CI/CD best practice. 