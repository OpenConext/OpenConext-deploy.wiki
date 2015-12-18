# Preparation

* Install Ansible
* Clone Openconext-deploy repository
* Adapt Ansible hosts hosts-file + setup connectivity to Ansible-node
* Create new certificates and passwords
* Prepare run-books etc

## Install Ansible
A standard ansible installation must be performed.

## Clone Openconext-deploy repository

```bash
git clone https://github.com/OpenConext/OpenConext-deploy.git
```

> when the Pull Request for issue 30 is not yet performed use:

```bash
git clone https://remold@github.com/remold/OpenConext-deploy.git
git checkout -b origin/30-use-secrets-file-for-provisioning-data
```

## Adapt Ansible hosts hosts-file + setup connectivity to Ansible node
Edit /etc/hosts and add the new Ansible node: <IP-address> <node-name>

Make sure you can connect via ssh from the Ansible host to the Ansible node
cd scripts
./gen_ocdemo_certs.sh env domain
./generate-new-passwords env domain



cp provision-diy.yml  provision-openconext-qa.yml
--- Uncomment (r41) role: vm_only_provision_eb_sr
--- Uncomment (r55) vm_only_bootstrap_ldap_attributes
--- Uncomment (r57) vm_only_bootstrap_ldap_attributes



vi  provision-openconext-qa
#!/bin/bash
set -e
if [ "$#" -ne 2 ]
then
  echo "Usage: ./provision-openconext-qa [YOUR_USERNAME_ON_TARGET_HOSTS] [ABSOLUTE_PATH_TO_SECRETS_FILE]"
  exit 1
fi
./ansible-env openconext-qa provision-openconext-qa.yml "$1" "$2"


cd host_vars/
cp diy01.coin.surf.net openconext-qa
DO NOT --- change IP-addresses

cd group_vars/
cp diy.yml openconext-qa.yml
--- change IP-addresses
--- change Email-addres

cd inventory
cp diy openconext-qa
--- change diy -> openconext-qa

cd files
cp -r vm openconext-qa
ln -s openconext-qa php-openconext-qa
ln -s openconext-qa java-openconext-qa

 cp diy/certs/engineblock.crt openconext-qa/certs/
 
 
---- Authz playground ignore errors:
Add 'ignore_errors: true' to  roles/authz-playground/tasks/main.yml
- name: ensure the service is started
  service: name=authz-playground enabled=yes state=started
  ignore_errors: true


------
./provision-openconext-qa centos /root/git/OpenConext-deploy/secrets/secret-vars.yml


ansible-playbook -v -i "inventory/openconext-qa" -u "centos" -K provision-openconext-qa.yml  --extra-vars="secrets_file=/root/git/OpenConext-deploy/secrets/secret-vars.yml"   

edit /etc/hosts
145.100.181.30 openconext-qa.openconext.org serviceregistry.openconext-qa.openconext.org api.openconext-qa.openconext.org
145.100.181.30 static.openconext-qa.openconext.org db.openconext-qa.openconext.org ldap.openconext-qa.openconext.org
145.100.181.30 engine.openconext-qa.openconext.org  profile.openconext-qa.openconext.org apis.openconext-qa.openconext.org
145.100.181.30 mujina-sp.openconext-qa.openconext.org mujina-idp.openconext-qa.openconext.org teams.openconext-qa.openconext.org
145.100.181.30 manage.openconext-qa.openconext.org grouper.openconext-qa.openconext.org authz.openconext-qa.openconext.org
145.100.181.30 voot.openconext-qa.openconext.org authz-admin.openconext-qa.openconext.org authz-playground.openconext-qa.openconext.org
145.100.181.30 pdp.openconext-qa.openconext.org engine-api.openconext-qa.openconext.org oidc.openconext-qa.openconext.org


After 1st run change provision-openconext-qa.yml
--- Comment (r41) role: vm_only_provision_eb_sr
--- Comment (r55) vm_only_bootstrap_ldap_attributes
--- Comment (r57) vm_only_bootstrap_ldap_attributes