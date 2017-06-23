=== General ===

* Terraform: The infrastructure bootstrapping and initialization tool
* Packer: The machine image build system
* Configuration Management: Puppet, Chef, etc.
  * Note: Terraform and Packer works with Configuration Management but do not replace it. 

* Q: What do we do to update the configuration of, say AWS CloudFront, after the fact of its creation?
* Q: What would happen if someone edited the terraform specification after the fact of the initial "apply"? 
  * A: Terraform generates a state file after application. It can compute delta of the declarations on top of a given state file, to generate the plan for the next application. Hence, this state file is very important to keep safe and accessible if incremental infrastructure changes are to be committed.  

=== Operational ===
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

=== Helpful Links ===
* https://blog.gruntwork.io/an-introduction-to-terraform-f17df9c6d180
* https://www.terraform.io/intro/getting-started/install.html