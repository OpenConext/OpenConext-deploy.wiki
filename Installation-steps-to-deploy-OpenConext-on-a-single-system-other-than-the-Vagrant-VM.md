# Installation steps

* Install Ansible
* Clone Openconext-deploy repository
* Adapt Ansible hosts hosts-file + setup connectivity to Ansible-target
* Create new certificates and passwords
* Prepare run-books etc
* Deploy to target
* Finalize

## Install Ansible
A standard ansible installation must be performed.

## Clone Openconext-deploy repository

```bash
git clone https://github.com/OpenConext/OpenConext-deploy.git
```

> when the Pull Request for issue 30 is not yet performed use:

```bash
git clone https://github.com/remold/OpenConext-deploy.git
git checkout 30-use-secrets-file-for-provisioning-data
```

## Adapt Ansible hosts hosts-file + setup connectivity to Ansible node
Edit /etc/hosts and add the new Ansible node: <IP-address> <target-name>

Make sure you can connect via ssh from the Ansible host to the Ansible target. Preferably using ssh-keys.


## Create new certificates and passwords
Two scripts are available to create new passwords and new certificates for the deployment. These scripts need to be used only once.

Replace <environment> with the name of the target.
Replace <domain> with the domain of the target.

```bash
cd scripts
./gen_ocdemo_certs.sh <environment> <domain>
./generate-new-passwords <environment> <domain>
cd ..
```

## Prepare run-books etc

```bash
cp provision-diy.yml  provision-<target>.yml
```

During first deployment a default provisioning has to be performed. Adapt the `provision-<target>.yml`:
* Uncomment (r41) role: `vm_only_provision_eb_sr`
* Uncomment (r55) `vm_only_bootstrap_ldap_attributes`
* Uncomment (r57) `vm_only_bootstrap_ldap_attributes`


```bash
cp host_vars/diy01.coin.surf.net host_vars/<target>
```

```bash
cp group_vars/diy.yml group_vars/<target>.yml
```

Change in `group_vars/<target>.yml`:
* IP-addresses
* Email-addres

Add in `group_vars/<target>.yml` below `  - "{{ tls_https.key_name }}"`:
```
  ca_certificates:
    - "{{ tls_https.ca_name }}"
```

Add in `group_vars/<target>.yml` below `  crt_name: star.{{ base_domain }}.pem`:
```
  ca_name: star.{{ base_domain }}_ca.pem
  bundle_name: star.{{ base_domain }}_ca_bundle.pem
```

Add in `group_vars/<target>.yml` below `  springapp_scopes: groups`:
```
  springapp_oidc_scopes: openid groups profile email organization userids entitlement
```

Copy inventory:

```bash
cp inventory/diy inventory/<target>
```
Change in `inventory/<target>`:
* change all references from`diy` or `diy01` to `<target>`


## Deploy to target

For a simple command to deploy the following script can be used:

```bash
#!/bin/bash
set -e
if [ "$#" -ne 2 ]
then
  echo "Usage: ./provision-openconext-qa [YOUR_USERNAME_ON_TARGET_HOSTS] [ABSOLUTE_PATH_TO_SECRETS_FILE]"
  exit 1
fi
./ansible-env <target> provision-<target>.yml "$1" "$2"
```

With this script the following command can be used:

```bash
./<scriptname> <username-on-target> <git-repo-directory>/secrets/secret-vars.yml
```

Without the script above the (complete) command is, replace all fields within <>:

```
ansible-playbook -v -i "inventory/<target>" -u "<username-on-target>" -K provision-<target>.yml  --extra-vars="secrets_file=<git-repo-directory>/secrets/secret-vars.yml"   
```

## finalize
edit `/etc/hosts` on target (replace `<ip-address>`, `<target>` and `<domain>`):

```
<ip-address> <target>.<domain> serviceregistry.<target>.<domain> api.<target>.<domain>
<ip-address> static.<target>.<domain> db.<target>.<domain> ldap.<target>.<domain>
<ip-address> engine.<target>.<domain>  profile.<target>.<domain> apis.<target>.<domain>
<ip-address> mujina-sp.<target>.<domain> mujina-idp.<target>.<domain> teams.<target>.<domain>
<ip-address> manage.<target>.<domain> grouper.<target>.<domain> authz.<target>.<domain>
<ip-address> voot.<target>.<domain> authz-admin.<target>.<domain> authz-playground.<target>.<domain>
<ip-address> pdp.<target>.<domain> engine-api.<target>.<domain> oidc.<target>.<domain>
```

After 1st run change `provision-openconext-qa.yml` on the ansible host:
* Comment (r41) role: `vm_only_provision_eb_sr`
* Comment (r55) `vm_only_bootstrap_ldap_attributes`
* Comment (r57) `vm_only_bootstrap_ldap_attributes`

Reboot the target system to make sure all changes has been activated.