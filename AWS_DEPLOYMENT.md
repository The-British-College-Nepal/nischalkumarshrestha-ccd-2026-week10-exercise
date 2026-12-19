# Week 10 Terraform AWS EC2 Provisioning Evidence

Fill out every field below after running `terraform apply`, verifying the Nginx webpage at `website_url`, and running `terraform destroy`.

- **Student Name:** Nischal Kumar Shrestha
- **Student ID:** c7576168
- **AWS Region:** us-east-1
- **Terraform Output `instance_id`:** i-08810e9d2aaf79937
- **Terraform Output `website_url`:** http://52.87.237.109
- **Cleanup Confirmed (`terraform destroy` Complete):** Yes (`Destroy complete! Resources: 2 destroyed.`)

## Reflection & Observations
1. **Plan & Apply Summary:** `terraform plan -var="student_name=nischalkumarshrestha"` resolved Ubuntu 22.04 AMI `ami-052747b81684b3dd7` and reported `Plan: 2 to add, 0 to change, 0 to destroy.` (`aws_security_group.web_sg` and `aws_instance.web_server`). `terraform apply` created `sg-0e826e26743ec36c0` in 7s and `i-08810e9d2aaf79937` in 16s, outputting `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` with `instance_id = "i-08810e9d2aaf79937"`, `public_ip = "52.87.237.109"`, and `website_url = "http://52.87.237.109"`. After ~45s, `curl http://52.87.237.109` returned `HTTP/1.1 200 OK` (`Server: nginx/1.18.0 (Ubuntu)`) with `<h1>Provisioned Automatically with Terraform on AWS EC2!</h1>`.
2. **Role of `terraform.tfstate`:** `terraform.tfstate` maps the HCL resource definitions (`aws_security_group.web_sg`, `aws_instance.web_server`) to their real AWS resource IDs (`sg-0e826e26743ec36c0`, `i-08810e9d2aaf79937`) and current attributes so Terraform can compute incremental diffs and cleanly destroy all managed resources. It must never be committed to GitHub because state files can contain sensitive metadata (IPs, ARNs, outputs, and potentially secrets/user_data) and cause concurrent state corruption across environments.
3. **`user_data.sh` Bootstrapping:** Passing `file("${path.module}/user_data.sh")` to `aws_instance.web_server.user_data` causes `cloud-init` to execute the shell script as `root` automatically on first boot (`apt-get update -y`, `apt-get install -y nginx`, writing `/var/www/html/index.html`, and enabling/restarting `nginx`). This eliminates manual SSH login, key-pair management, and interactive package installation, making the server reproducible and immutable.
4. **AWS Console (Week 2) vs. Terraform HCL (Week 10):** Provisioning via AWS Console requires error-prone manual clicks across AMI selection, security group rules, and post-launch SSH setup, with no built-in version history or single-command teardown. Terraform HCL stores the entire infrastructure topology in version-controlled code (`main.tf`, `outputs.tf`, `variables.tf`), supports automated validation (`terraform fmt`, `terraform validate`) in GitHub Actions, and creates or destroys the full stack consistently in seconds.
5. **Cleanup Verification:** Ran `terraform destroy -var="student_name=nischalkumarshrestha"`, which terminated `i-08810e9d2aaf79937` in 32s and deleted `sg-0e826e26743ec36c0` in 2s (`Destroy complete! Resources: 2 destroyed.`). Verified via AWS EC2 APIs (`boto3`) that `describe_instances(InstanceIds=['i-08810e9d2aaf79937'])` returned state `terminated` (`Code: 48`) and `describe_security_groups(GroupIds=['sg-0e826e26743ec36c0'])` raised `InvalidGroup.NotFound`.
