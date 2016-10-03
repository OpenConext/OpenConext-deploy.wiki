## WARNING
**This document is here for historic purposes only. You should use the CentOS7 manual **

# Introduction
This document describes how to deploy the OpenConext platform to a host of your own choice. The deployment is done using Ansible. The host should be provisioned with either Redhat Enterprise 6 or CentOS 6. 

Please make sure you have these characteristics of your setup available before you start:
```
<target_ip> = The ip address or hostname of your target machine, e.g. 192.168.66.100

<environment> =  The environment you are deploying for, e.g. ocdemo, test, qa

<domain> = The domain domain part of your deployment, for example "openconext.org"
Note that your platform will be deployed with hosts named: *.<environment>.<domain>, so for example *.ocdemo.openconext.org
```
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
## Setup connectivity to the destination host

Make sure you can connect via ssh from the Ansible host to the Ansible target. Preferably using ssh-keys. 

## Create new certificates and passwords
Two scripts are available to create new passwords and new certificates for the deployment. These scripts need to be used only once (all passwords and certificates will be overwritten when the scripts run again)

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
cp provision-template.yml  provision-<target>.yml
```

```bash
cp host_vars/template.yml host_vars/<target_ip>.yml (where <target_ip> is the ip address or hostname of your target machine)
```

```bash
cp group_vars/template.yml group_vars/<environment>.yml 
```

Change in `group_vars/<target>.yml`:
* IP-addresses (search and replace 192.168.66.100)
* Email-address (search and replace root@localhost)

Copy inventory:

```bash
cp inventory/template inventory/<environment>
```
Change in `inventory/<environment>`:
* change all references from `192.168.66.100` to `<target_ip>`
* change all references from `template` to `<environment>` (including template:children !)

## Deploy to target

```
ansible-playbook -v -i "inventory/<environment>" -u "<username-on-target>" -K provision-<environment>.yml  --extra-vars="secrets_file=secrets/secret-vars.yml"   
```

## Issue with AuthZ-server and AuthZ-admin
Depending on the speed of your VM (or so it seems, we have not been able to nail the issue) an error may occur when the ansible scripts check for the presence of the authz-server and authz-admin service. This check fails, even though the services are running correctly at the target host. A workaround is to restart the deploy (which will skip most of the work done already). 
Also see: https://github.com/OpenConext/OpenConext-deploy/issues/70

## finalize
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
You should now be able to connect to https://<target>.<domain> to get the OpenConext VM portal page which provides access to all components.