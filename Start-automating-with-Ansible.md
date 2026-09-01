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

<img width="144" height="136" alt="image" src="https://github.com/user-attachments/assets/ec00c94c-fb92-4b02-ba3d-fcc19e9ce486" />

Verify your Inventory with:

`ansible-inventory -i inventory.ini --list`

Ping the group (myhosts) in the inventory with:

`ansible myhosts -m ping -i inventory.ini`


Inventory can be either in .yaml or .ini

.ini is simpler and easier to read, but are for a smaller number or nodes.
.yaml are better for managing a larger amount of nodes, due to not beeing flat with cross-references and rather one big group with hierarchy.
This is just about the same, its just more about preference.

Examples:

<img width="564" height="630" alt="image" src="https://github.com/user-attachments/assets/9c3c4280-bf44-4b12-94bc-7345ca572113" />



<img width="524" height="696" alt="image" src="https://github.com/user-attachments/assets/582ffb27-b18e-4d22-b6e8-17e66e2435d7" />

Source:https://runbook.academy/courses/ansible/lessons/ansible-inventory-ini-and-yaml/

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
<img width="213" height="68" alt="image" src="https://github.com/user-attachments/assets/a3201906-4036-45cb-a0a9-79ba76bf4eda" />

* Crate Varbiables for the Nodes for it not to look like a math problem and make it simpler:

<img width="351" height="221" alt="image" src="https://github.com/user-attachments/assets/5ff4a7a7-7126-434d-bd7b-0e849a63f90e" />


This is just some basic Stuff, for more tips and informations go to the ansible documentation, this is also the source of this documentation:
https://docs.ansible.com/projects/ansible/latest/getting_started/get_started_inventory.html
