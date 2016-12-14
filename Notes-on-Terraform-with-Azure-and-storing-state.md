From Slack on 13 Dec 2016:

---

Peter Burkholder (DCA, he, 🚴🏼) [12:34 PM]  
Charity has some good posts on Terraform, e.g.: https://charity.wtf/2016/03/30/terraform-vpc-and-why-you-want-a-tfstate-file-per-env/
 charity.wtf mipsytipsy
Terraform, VPC, and why you want a tfstate file per env
How to blow up your entire infrastructure with this one great trick!  Or, how you can isolate the blast radius of terraform explosions by using a separate state file per environment. 
 
 

M. Adam Kendall (Salem VA) [12:35 PM]  
@amanda that’s currently in the Brewfile to install libgit2, probably should be part of the `seekrets-install` instead so its more standalone @alain can you make that change?

Alain Hoang (18F, HOU, him, 8-5CT) [12:36 PM]  
I was going to suggest having a check in seekrets install for libgit2

Amanda Robinson (DC • she/her) [12:38 PM]  
I think installing it as part of the seekrets install would be ideal. We want this to _just work_ so that we’ve got the lowest barrier to entry possible.

M. Adam Kendall (Salem VA) [12:42 PM]  
@peterb btw, this is why we have our terraform split into modules, and stacks (our envs) https://github.com/18F/cg-provision/tree/master/terraform
 GitHub
18F/cg-provision
cg-provision - cloud.gov infrastructure provisioning and deployment 
 
 

Alain Hoang (18F, HOU, him, 8-5CT) [12:42 PM]  
Okay, submitted a patch to just install

Jay Huie (DC) [12:43 PM]  
@peterb - Re: TFState — Jez’s pattern was to keep it in S3 and let the CI/CD pull the trigger on it

Tim Spencer [12:58 PM]  
re: terraform:  Another good practice that seems obvious, but many folks seem to not end up doing is  to make all environments as standalone as possible.  Sharing things (like chef-server, DNS) between environments seems like a good thing to do, but it means that you have to hardcode in stuff on both ends so that you can access resources in other environments, it provides a path for attackers to lateral between environments, and it means that it’s harder to give full control of environments to people who you aren’t able to give production access to as well.

Tim Spencer [1:04 PM]  
Something that seems to be working in login.gov is to make use of the AWS VPC internal dns stuff so that internal things can all talk to each other using the same names in each environment (like chef.login.gov.internal and elk.login.gov.internal), and to have all the infrastructure built out in each environment with code (elk, jenkins, chef, so far).

Tim Spencer [1:11 PM]  
Not sure if that helps or not, but I’m really liking making everything standalone.  In my previous gig, I had all sorts of problems because we had a centralized chef-server for all environments, and it meant we needed to write all sorts of administrative tools that constrained people’s behaviors so that they were approved types of changes, signed off on, etc.  It was a pain to build/manage all that tooling, but we had to, because FEDRAMP and SOC2 both required us to have controls on who could make changes to the production environments, yet we still wanted engineers to be able to make changes to their dev/qa environments.  I would much rather us control this kind of access on a per-environment basis, so that we can use the tools in an uninhibited fashion.

M. Adam Kendall (Salem VA) [1:23 PM]  
@tspencer cloud.gov handles the FedRAMP aspects by controlling who can commit/merge to our GitHub repos, and who has access to our CI/CD server. No manual deployments. If it doesn’t come through git and CI/CD server, it doesn’t go out.

Tim Spencer [1:28 PM]  
Right.  We are moving towards that too.  I’ve got our CI/CD servers set up in each environment, and we will be only allowing changes from them, and we control access to those servers on a per-environment basis.  We aren’t quite there yet, but it’s clearly the right direction to go.

Peter Burkholder (DCA, he, 🚴🏼) [2:03 PM]  
g-devops is a great place to work!  Thanks - I'd not brought up the idea of standalone environments. but this helps me better articulate the arguments around that.

Bret Mogilefsky (SF | he/him) [2:35 PM]  
The nice thing about doing things this way is that you can meet compliance requirements simply by controlling who has access to which branches in GitHub, setting branches to be protected and require review, etc. That’s saved us enormous effort on cloud.gov, and is a huge leg up on the change-control-review-boards, etc. that FISMA seems to have been designed around.
 Tim Spencer
Right.  We are moving towards that too.  I’ve got our CI/CD servers set up in each environment, and we will be only allowing changes from them, and we control access to those servers on a per-environment basis.  We aren’t quite there yet, but it’s clearly the right direction to go.
Posted in #g-devopsYesterday at 1:28 PM 

[2:35]  
From GitHub out, it’s robots all the way down.
