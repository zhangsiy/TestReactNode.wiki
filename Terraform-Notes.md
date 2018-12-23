## General

* Terraform: The infrastructure bootstrapping and initialization tool
* Packer: The machine image build system
* Configuration Management: Puppet, Chef, etc.
  * Note: Terraform and Packer works with Configuration Management but do not replace it. 

* Q: What do we do to update the configuration of, say AWS CloudFront, after the fact of its creation?
* Q: What would happen if someone edited the terraform specification after the fact of the initial "apply"? 
  * A: Terraform generates a state file after application. It can compute delta of the declarations on top of a given state file, to generate the plan for the next application. Hence, this state file is very important to keep safe and accessible if incremental infrastructure changes are to be committed.  

## Operational
* Use Gulp to manage the logistics for TF invocations, this can include but not limited to
  * Retrieval of AWS secrets from some safe place
  * Setup Environment variables
  * Configure Terraform, including where to look for the tip state file
  * Generate TF Plan
  * TF apply
* Generate TF plan
  * And review all the actions to be taken by TF
* Apply TF
  * If review of the plan is good, apply it.

### Move resources from one state to another
* Generally follow the steps from the below SO link, where we download remote states via "state pull" and then operate on the resources via "state mv". Finally upload the states via "state push"
* Important notes before proceeding
  * Make sure you use the proper version of terraform executable.
    * If state was produced with an incompatible version of terraform to what you have locally, this is a problem.
  * For Windows, use console and not Powershell. 
    * Powershell results in malformed state files when using "state pull"
* First go to remote backend, and make sure the state files have proper backups
* Download states, for both the "source" and "destination" projects 
  * Go to the local repository
  * Ensure terraform is properly initialized to track the corresponding remote state. (E.g. if you track different environments via different paths in the S3 bucket)
  * Run "terraform state pull > {env}.tfstate"
* Perform the resource movements
  * Run "terraform state mv -state={path-to-source-state} -state-out={path-to-dest-state} {resource-id} {resource-id}"
* Upload the updated states of both source and destination
  * Run "terraform state push {state path}"
* Update terraform files to match the updated state allocation
* Test by running "terraform plan" and expect to see "no infrastructure changes detected" 

## Helpful Links
* https://blog.gruntwork.io/an-introduction-to-terraform-f17df9c6d180
* https://www.terraform.io/intro/getting-started/install.html