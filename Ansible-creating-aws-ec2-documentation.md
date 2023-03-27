To configure server for aws ec2 creation: 

1. Add ppa:ansbile repository to apt:

`sudo add-apt-repository --yes --update ppa:ansible/ansible`

2. Install software software-properties-common:

`sudo apt install software-properties-common`

3. Install ansible:

`sudo apt-get install ansible`

4. Install the following ansible collections: 
    
    a. `ansible-galaxy collection install community.aws`
    b. `ansible-galaxy collection install amazon.aws`
    c. `ansible-galaxy collection install newrelic.newrelic-infra`

5. Add pem key to .ssh directory
   a. `cd ~/.ssh/`
   b. vi insertnameofpemkey.pem
   c. paste private key and save

6. Set pem key permissions so only owner can read
   a. `chmod 400 nameofpemkey.pem`

7. Add pem key to ssh-agent
   a. `ssh-agent bash`
   b. `ssh-add ~/.ssh/nameofpemkey.pem`

8. Define ansible inventory file
   a. `cd /path/of/desired/inventory/file`
   b. `curl https://raw.githubusercontent.com/grandiris72/ansible-playbooks/main/aws_ec2.yaml`
 

9. Point the ansible.cfg to inventory file
   a. `vi /etc/ansible/ansible.cfg`
   b. add the following text block to ansible.cfg if not already present: 
      [defaults]
      inventory = /path/tofile/aws_ec2.yml


