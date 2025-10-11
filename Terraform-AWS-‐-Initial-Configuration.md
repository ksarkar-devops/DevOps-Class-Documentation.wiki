# Install AWS CLI

```bash
sudo yum update -y
sudo yum install python3-pip -y
sudo python3 -m pip install awscli
aws --version
```

# Install Terraform

```bash
sudo yum update -y
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo yum -y install terraform
terraform version
```

# AWS Config

```bash
mkdir ~/terraform-project
cd ~/terraform-project
```

```
aws configure
```

* AWS Access Key ID: `AWS Profile` > `Security Credentials`
* AWS Secret Access Key: From my keepass
* Default region: `us-east-1`
* Output format: `json`
