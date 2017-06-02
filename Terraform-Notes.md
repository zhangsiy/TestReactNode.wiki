* Terraform: The infrastructure bootstrapping and initialization tool
* Packer: The machine image build system
* Configuration Management: Puppet, Chef, etc.
  * Note: Terraform and Packer works with Configuration Management but do not replace it. 

* Q: What do we do to update the configuration of, say AWS CloudFront, after the fact of its creation?
* Q: What would happen if someone edited the terraform specification after the fact of the initial "apply"? 

=== Helpful Links ===
* https://blog.gruntwork.io/an-introduction-to-terraform-f17df9c6d180
* https://www.terraform.io/intro/getting-started/install.html