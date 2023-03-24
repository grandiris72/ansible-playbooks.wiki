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
    c.`ansible-galaxy collection install newrelic.newrelic-infra`

