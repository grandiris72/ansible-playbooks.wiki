To configure server for aws ec2 creation: 

1. Add ppa:ansbile repository to apt:

`sudo add-apt-repository --yes --update ppa:ansible/ansible`

2. Install software software-properties-common:

`sudo apt install software-properties-common`

3. Install pip3 
   - `sudo apt install python3-pip -y`

4. Install botocore
   - `sudo apt-get install -y python3-botocore`

5. Install boto3
   - `pip3 install boto3`

6. Install ansible:

`sudo apt-get install ansible -y`

7. Install the following ansible collections: 
   - `ansible-galaxy collection install community.aws`
   - `ansible-galaxy collection install amazon.aws`
   - `ansible-galaxy install newrelic.newrelic-infra`

8. Add pem key to .ssh directory
   - `cd ~/.ssh/`
   - `vi insertnameofpemkey.pem`
   - `paste private key and save`

9. Set pem key permissions so only owner can read
   - `chmod 400 nameofpemkey.pem`

10. Add pem key to ssh-agent
   - `ssh-agent bash`
   - `ssh-add ~/.ssh/nameofpemkey.pem`

11. Define ansible inventory file
   - `cd /path/of/desired/inventory/file`
   - `wget https://raw.githubusercontent.com/grandiris72/ansible-playbooks/main/aws_ec2.yaml`
   - `wget https://raw.githubusercontent.com/grandiris72/ansible-playbooks/main/createawsec2instance.yml`
 

12. Point the ansible.cfg to inventory file
   - `vi /etc/ansible/ansible.cfg`
   - add the following text block to ansible.cfg if not already present: 
      
      ```
      [defaults]
      inventory = /path/tofile/aws_ec2.yml
      ```