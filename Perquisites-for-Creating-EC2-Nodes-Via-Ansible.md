1. Create iam user and generate ssh key
   - Ec2 -> network and security -> key pairs -> create key pair

2. Assign iam role to Ansible control node
  - iam role must have sufficient privileges to generate Ec2 nodes
  - Right click Ansible control node -> security -> Modify iam role (node must be stopped to apply)

3. Build launch template to include basic node infomration
  - os: ubuntu:latest
  - storage: as needed
  - ssh key: name of key generated in step 1
