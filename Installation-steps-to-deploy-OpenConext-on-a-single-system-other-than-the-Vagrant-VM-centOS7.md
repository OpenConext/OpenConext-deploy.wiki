# Introduction
This document describes how to deploy the OpenConext platform to a host of your own choice. The deployment is done using Ansible. The host should be provisioned with either Redhat Enterprise 7 or CentOS 7 and needs at least 4 GB of RAM.

Please make sure you have these characteristics of your setup available before you start:

* *target_ip* = The ip address or hostname of your target machine, e.g. 192.168.66.100
* *environment* =  A unique name you are deploying for, e.g. ocdemo, test, qa, acc, prod
* *domain* = The domain domain part of your deployment, for example "openconext.org"


# Installation steps

* Install Ansible
* Clone Openconext-deploy repository
* Checkout the Centos7 branch:
* Adapt Ansible hosts hosts-file + setup connectivity to Ansible-target.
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
checkout the centos7 branch:
```bash
git checkout engineblock5-centos7
```
## Setup connectivity to the destination host

Make sure you can connect via ssh from the Ansible host to the Ansible target. Preferably using ssh-keys. 

## Create a new environment
A script is available to provision a new environment. It will create the a new environment directory under environments/ and it will create all necessary passwords and (self-signed) certificates

Replace <environment> with the name of the target.
Replace <domain> with the domain of the target.

```bash
./prep-env <environment> <domain>

```

## Prepare run-books etc

```bash
cp provision-template.yml  provision-<environment>.yml
```

```bash
cp environments/<environment>/host_vars/template.yml environments/<environment>/host_vars/<target_ip>.yml (where <target_ip> is the ip address or hostname of your target machine)
```

Change in `environments/<environment>/group_vars/<target>.yml`:
* IP-addresses (search and replace 192.168.66.100)
* Email-address (search and replace root@localhost)


Change in `environments/<environment>/inventory`:
* change all references from %target_host% to `<target_ip>`

## Deploy to target

```
ansible-playbook -v -i "environments/<environment>/inventory" -u "<username-on-target>" -K provision-<environment>.yml  --extra-vars="secrets_file=environments/<environment>/secrets/<environment>.yml"   
```

## Allow access to authz-admin interface
If you plan to use the OAuth component, you need administrative access to the authz-admin interface (accessible at https://authz-admin.<domain>. You need to manually create a team in order to be able to access it with the name authz_admins. To do this, please follow these steps:
* Login to the teams web interface. Go to https://teams.<domain>, and click "login". Enter admin/admin in Mujina and continue
* Click on "add team". 
* Use "authz_admins" as team name, and tick the two checkboxes. 
* Click on create, and you should now be member of the team "authz_admins"
* You can now access the authz_admin administrative interface. 

This will be automated in the future. 


## Finalize
If you use a public domain, you can add the following entries to the DNS:
```
static.<target>.<domain>
serviceregistry.<target>.<domain>
engine.<target>.<domain>
profile.<target>.<domain>
mujina-sp.<target>.<domain>
mujina-idp.<target>.<domain>
teams.<target>.<domain>
grouper.<target>.<domain>
authz.<target>.<domain>
authz-admin.<target>.<domain>
voot.<target>.<domain>
authz-playground.<target>.<domain>
lb.<target>.<domain>
apps.<target>.<domain>
ldap.<target>.<domain>
db.<target>.<domain>
pdp.<target>.<domain>
engine-api.<domain>
aa.<target>.<domain>
multidata.<target>.<domain>
oidc.<target>.<domain>
welcome.<target>.<domain>
```

If you want to use your hosts file edit `/etc/hosts` on target and the machine from which the target is accessed:
```
<ip-address> <target>.<domain>
<ip-address> serviceregistry.<target>.<domain> api.<target>.<domain>
<ip-address> static.<target>.<domain> db.<target>.<domain> ldap.<target>.<domain>
<ip-address> engine.<target>.<domain>  profile.<target>.<domain> apis.<target>.<domain>
<ip-address> mujina-sp.<target>.<domain> mujina-idp.<target>.<domain> teams.<target>.<domain>
<ip-address> manage.<target>.<domain> grouper.<target>.<domain> authz.<target>.<domain>
<ip-address> voot.<target>.<domain> authz-admin.<target>.<domain> authz-playground.<target>.<domain>
<ip-address> pdp.<target>.<domain> engine-api.<target>.<domain> oidc.<target>.<domain>
```

After 1st run change `provision-template.yml` on the ansible host:
* Comment (r41) role: `vm_only_provision_eb_sr`
* Comment (r55) `vm_only_bootstrap_ldap_attributes`
* Comment (r57) `vm_only_bootstrap_ldap_attributes`

Please check your firewall settings (iptabels -L) as these were not modified by the install. Access to port 443 is required to use the platform. If your setup did (yet) not allow access to port 443, you may need to restart the Shibboleth service to allow it to fetch metadata from the https://engine.<target>.<domain>

Reboot the target system to make sure all changes has been activated. 
You should now be able to connect to https://welcome.<domain> to get the OpenConext VM portal page which provides access to all components.