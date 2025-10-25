Project: Interacting with AWS CLI

	- Technologies: AWS, Linux

Description:

	- Install & configure AWS CLI to connect to AWS account

	- Create EC2 Instance using AWS CLI with Security Group configuration

	- Create SSH key pair

	- Create IAM resources (User, Group, Policy) using AWS CLI

	- List and browse AWS resources using AWS CLI

- Install & configure AWS CLI to connect to AWS account
	- Install and Configure AWS Command Line Tools
		- brew install awscli
		- aws --version
	- Configure AWS CLI to connect to AWS account
		- aws configure
			- AWS Access Key ID [None]:
			- AWS Secret Access Key [None]:
			- Default region name [None]:eu-central-1
			- Default output format [None]: json
		- verify config
			- ls ~/.aws/
			- cat ~/.aws/config
			
```bash
[default]
region = eu-central-1
output = json
```
		- verify credentials config
			- cat ~/.aws/credentials
```bash
[default]
aws_access_key_id = #@!#$#@#$
aws_secret_access_key = /#$@#$#@$#@$#
```
	
	- Create new EC2 Instance, below is the template, parameter needs to be filled.
```bash
aws ec2 run-instances
	--image-id [IMAGE-ID]
	--count 1
	--instance-type [INSTANCE-TYPE]
	--key-name [KEY-NAME]
	--security-group-ids [SECURITY-GROUP-ID]
	--subnet-id [SUBNET-ID]

```
	- Create new Security Group
		- list existing security groups
			- aws ec2 describe-security-groups
		- get vpc id
			- aws ec2 describe-vpcs
				- "VpcId": "vpc-34232434"
		- aws ec2 create-security-group --group-name my-sg --description "MySG" --vpc-id vpc-34232434
			- copy security group id
				- SET [SECURITY-GROUP-ID]
			- aws ec2 describe-security-groups --group-ids sg-#!@#@
			- set inbound rule
``bash
aws ec2 authorize-security-group-ingress \
--group-id sg-rewrewrew \
--protocol tcp \
--port 22 \
--cidr [PERSONAL-IP]/32
```

	- Create new SSH key pair,
		- SET [KEY-NAME] to MyKpCli
```bash
aws ec2 create-key-pair \ 
--key-name MyKpCli \
--query 'KeyMaterial' \
--output text > MyKpCli.pem
```

	- Get Subnet ID
		- aws ec2 describe-subnets
		- SET [SUBNET-ID]

	- Create instance and verify
		- aws ec2 describe-instances
			- copy public address
	- permission
		-chmod 400 MyKpCli.pem
	- Connect
		- ssh -i MyKpCli.pem ec2-user@public-ip-copied

- Filter and Query
	- Filter = pick components
	- Query = pick specific attributes of components
	- aws ec2 describes-instances
		-

- IAM 
	- create security group [MyGroupCli]
		- aws iam create-group --group-name MyGroupCli
	- create user [MyUserCli]
		- aws iam create-user --user-name MyUserCli
	- aws iam add-user-to-group --user-name MyUserCli --group-name MyGroupCli
	- aws iam get-group --group-name MyGroupCli
	- aws iam attach-group-policy 
		- policy
			- is a group of permssions
				- permission: AmazonEC2FullAccess
				- ARN : aws:iam::aws:policy/AmazonEC2FullAccess
	- get arn of policy "AmazonEC2FullAccess
		- aws iam list-policies --query 'Policies[?PolicyName=='AmazonEC2FullAccess'].Arn' --output text
	- attach group policy to group [MyGroupCli]
		- aws iam attach-group-policy --group-name MyGroupCli --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
	- list attached group policies of group [MyGroupCli]
		- aws iam list-attached-group-policies --group-name MyGroupCli
--Create credential for new user
	- aws iam create-login-profile --user-name MyUserCli --password MyPassword! --password-reset-required
	- login with userid: MyUserCli, password: MyPassword!, account id: copy from ARN
	- try to reset password but fail,
		- vim changePwdPolicy.json
		- aws iam create-policy --policy-name changePwd --policy-document file//changePwdPolicy.json
		--Attch [change password] policy to group
			- aws iam attach-group-policy --group-name MyGroupCli --policy-ar arn:aws:am::33067354330:policy/changePwd
	--Reset Password
--Create Access Key For new user
	- aws iam create-access-key --user-name MyUserCli
--export AWS_ACCESS_KEY_ID=AKfsfsdfdfd
--export AWS_SECRET_ACCESS_KEY=fdsfdsfdsfdsfdsf
--aws ec2 describe-instance

Delete AWS resources
	- aws ec2 

- Additional Notes
	- How AWS Command Work
		- aws <command> <subcommand> [options and parameters]
			- command [AWS service]
				- example : EC2
			- subcommand [which operation]
				- example :
					- run-instances
					- configure key pair
					- create-security-group
