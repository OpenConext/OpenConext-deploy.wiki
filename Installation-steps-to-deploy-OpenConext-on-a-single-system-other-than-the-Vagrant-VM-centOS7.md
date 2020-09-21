# Introduction
This document describes how to deploy the OpenConext platform to a host of your own choice. The deployment is done using Ansible, which is run from your local workstation. The host should be provisioned with either Redhat Enterprise 7 or CentOS 7 and needs at least 6 GB of RAM.

Please make sure you have these characteristics of your setup available before you start:

* *target_ip* = The ip address or hostname of your target machine, e.g. 192.168.66.100
* *environment* =  A unique name you are deploying for, e.g. ocdemo, test, qa, acc, prod
* *domain* = The domain domain part of your deployment, for example "openconext.org"


# Installation steps

* Prepare your machine 
* Install Ansible
* Clone Openconext-deploy repository
* Adapt Ansible hosts hosts-file + setup connectivity to Ansible-target.
* Create new certificates and passwords
* Prepare run-books etc
* Deploy to target
* Finalize

## Prepare your machine

Make sure you have a fresh install of CentOS7, fully updated. Make sure that the firewall is allowing traffic to port 22 (SSH) and 443 (HTTPS) from your local workstation.

## Install Ansible
A standard ansible installation must be performed on your local workstation.

## Clone Openconext-deploy repository

On your local workstation:
```bash
git clone https://github.com/OpenConext/OpenConext-deploy.git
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

Run
```bash
cp environments-external/<environment>/host_vars/template.yml environments-external/<environment>/host_vars/<target_ip>.yml
```
(where `<target_ip>` is the ip address or hostname of your target machine, whatever is set in your inventory file)

Change in `environments-external/<environment>/inventory`:
* change all references from %target_host% to `<target_ip>`

When you install OpenConext, it adds a loadbalancer in front of the applications, and it listens on _two_ ip addresses: One IP address that should be restricted from the internet, and one public ip address. The restricted IP address is meant for internal API's and management applications, the public ip address is for public applications, like Engineblock. It's recommended that your VM has two public ip addresses for this purpose. You need to configure those ip addresses in the group_vars file. Please change the configured 127.0.0.1 and 127.0.0.2 address in the group_vars to your public ip addresses:

Change in `environments-external/<environment>/group_vars/<environment>.yml`:

 `haproxy_sni_ip.ipv4` <br>
 `haproxy_sni_ip_restricted.ipv4`

If you have ipv6 addresses, you can change the ipv6 equivalents as well.

If you don't have the luxury of two public ip addresses, you can leave the haproxy_sni_ip_restricted.ipv4 as it is, and only use configure haproxy_sni_ip.ipv4. You then need to make sure that the applications are move to the unrestricted ip address. 
You need to configure the following:
Change in `environments-external/<environment>/group_vars/<environment>.yml`:
Look at:
```
haproxy_applications:
```
Remove all lines that have:
```
restricted: yes
```

If you use a public domain, you can add the following entries to the DNS:
Public unrestricted ip address:

```
welcome.<domain>
authz-playground.<domain>
authz.<domain>
db.<domain>
engine.<domain>
mujina-idp.<domain>
mujina-sp.<domain>
connect.<domain>
profile.<domain>
static.<domain>
teams.<domain>
voot.<domain>
```
Public restricted ip address:
```
authz-admin.<domain>
aa.<domain>
pdp.<domain>
engine-api.<domain>
manage.<domain>
```

If you want to use your hosts file edit `/etc/hosts` on target and the machine from which the target is accessed:
```
<ip-address_restricted> aa.<domain> authz-admin.<domain> engine-api.<domain>  manage.<domain> pdp.<domain> 
<ip-address_unrestricted> welcome.<domain>
<ip-address_unrestricted> authz-playground.<domain> authz.<domain> db.<domain>
<ip-address_unrestricted>  engine.<domain> mujina-idp.<domain> mujina-sp.<domain> connect.<domain>
<ip-address_unrestricted> static.<domain> teams.<domain> voot.<domain> profile.<domain> 
```

## Deploy to target

Run the provision script. It's a wrapper around ansible-playbook, and takes the following three arguments:
```
provision name_of_the_environment remote_username location_of_your_secrets
```

This becomes:

```
./provision <environment> <remoteusername> environments-external/<environment>/secrets/<environment>.yml   
```

## Minimal Installation Feature
The deploy playbook contains a feature to forego installation of secondary applications and only install the basic EngineBlock, ServiceRegistry and Profile applications. These form the core of the OpenConext ecosystem. Apply this feature by adding 'minimal_install=1' to the 'extra-vars' when invoking ansible-playbook. For example,:

```
./provision <environment> <remoteusername> environments-external/<environment>/secrets/<environment>.yml --extra-vars=minimal_install=1
```

This feature will prevent the installation of the Shibboleth, Teams, Mujina (IdP and SP), Authz and Voot applications. This also means the basic support for Java and Tomcat is not required (so not installed). 

Using this Minimal Installation feature installs the ServiceRegistry application without a federated login enabled. The 'example-auth' module of the embedded SimpleSamlPHP library is enabled and allows local login using the default 'admin' user and the add password as specified in the relevant secrets file under 'janus_ssp_auth_admin_password'.

After specifying a correct IdP in the ServiceRegistry and enabling this IdP for at least the EngineBlock, Profile and ServiceRegistry SPs, the federative-login can be enabled by setting the 'auth' option in /opt/openconext/OpenConext-serviceregistry/simplesamlphp/modules/janus/app/config/config_janus_core.yml from 'example-auth' to 'default-sp'. Optionally, the 'example-auth' module can be removed from the relevant modules directory and from the simplesamlphp/config/authsources.php specification.

## Finalize

After 1st run you can remove the role to provision all entities to Engineblock. Make sure you have the file playbook.yml present in your environment directory (so environments-external/<environment/playbook.yml) with these contents:
```
---
- hosts: all
```

Please check your firewall settings (iptabels -L) as these were not modified by the install. Access to port 443 is required to use the platform. If your setup did (yet) not allow access to port 443, you may need to restart the Shibboleth service to allow it to fetch metadata from the `https://engine.<target>.<domain>`

Reboot the target system to make sure all changes has been activated. 
You should now be able to connect to `https://welcome.<domain>` to get the OpenConext VM portal page which provides access to all components.

# Adding new https certificates to your already installed OC box

Adding a new certificate to the OC box is not too difficult. Even though OC deploys several services, https is terminated at the HAproxy loadbalancers. We only need to update the certificates there.

* Get yourself a new certificate with either *.yourdomain.org or with all the names in use for the OC services as subject altnames. Having separate certificates on a per service basis is not recommended for a VM setup
* Make sure you have 1 file containing both the certificate as well as the (intermediate) CA certificate(s), in that order.
* Copy the file with certificate and CA to the files directory in your environment, `environments-external/<environment>/files/certs`. Make sure the cert is named `star.<environment>.pem`
* Copy the key of your certificate to the secret file in your environment, `environments/<environment>/secrets/<environment>.yml`, by replacing the value of the https_star_private_key key. Take care to maintain the indentation of 2 spaces or your yml file will no longer be correctly formatted! 
* Rerun the Ansible deployment scripts for the loadbalancer only, by adding "--tags lb" to the provision script