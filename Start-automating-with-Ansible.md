The installation of Ansible is simple:
apt install ansible

After that it is recommended making a new directory for the Ansible Playbooks and Inventory:
`mkdir ansible_quickstart && cd ansible_quickstart`

## Building an inventory


The Inventory is a central File in which Nodes and Network informations are written down.
It is used to manage a large amount of Nodes with one Script or Command.

For the hosts you will need the IP Address or a fully qualified domain name of at least on host.
It is important for each Host/Node to have their Public Key in the authorzied_keys file.

For the inventory you have to create the inventory.ini file in the same directory you created before.
Add a group (like myhosts) to the file and specify the IP address or FQDN to put hosts into that specific group.

Example:
`[myhosts] \n
 192.0.2.50 \n
 192.0.2.51 \n
 192.0.2.52`

Verify your Inventory with:

`ansible-inventory -i inventory.ini --list`

Ping the group (myhosts) in the inventory with:

`ansible myhosts -m ping -i inventory.ini`


Inventory can be either in .yaml or .ini

.ini is simpler and easier to read, but are for a smaller number or nodes.
.yaml are better for managing a larger amount of nodes, due to not beeing flat with cross-references and rather one big group with hierarchy.
This is just about the same, its just more about preference.

Examples:

`# inventory/hosts.ini
[webservers]
web01.example.com
web02.example.com

[databases]
db01.example.com ansible_host=192.0.2.31
db02.example.com ansible_host=192.0.2.32

[cache]
cache01.example.com

[production:children]
webservers
databases

[production:vars]
ntp_server=ntp.example.com
environment_name=production`


`# inventory/hosts.yml
all:
  children:
    cache:
      hosts:
        cache01.example.com:
    production:
      children:
        webservers:
          hosts:
            web01.example.com:
            web02.example.com:
        databases:
          hosts:
            db01.example.com:
              ansible_host: 192.0.2.31
            db02.example.com:
              ansible_host: 192.0.2.32
      vars:
        ntp_server: ntp.example.com
        environment_name: production`

### Tips for an Inventory
* Group Names are unique and case sensitive
* Avoid Space and dont put Numbers in front of it (use floor_19, not 19th_floor)
* Group hosts in your inventory logically according to their What, Where, and When.

What
Group hosts according to the topology, for example: db, web, leaf, spine.

Where
Group hosts by geographic location, for example: datacenter, region, floor, building.

When
Group hosts by stage, for example: development, test, staging, production.


* Create one Metagroup that organized multiple groups in your inventory, (kinda like .yaml but much more readable and clean in .ini lol)

* Crate Varbiables for the Nodes for it not to look like a math problem and make it simpler:

Example:
`webservers:
  hosts:
    webserver01:
      ansible_host: 192.0.2.140
      http_port: 80
    webserver02:
      ansible_host: 192.0.2.150
      http_port: 443`


This is just some basic Stuff, for more tips and informations go to the ansible documentation:
https://docs.ansible.com/projects/ansible/latest/getting_started/get_started_inventory.html
