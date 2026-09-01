Playbooks are automation scrips written in .yaml to deploy and configure managed nodes.

Playbook
A list of plays that define the order in which Ansible performs operations, from top to bottom, to achieve an overall goal.

Play
An ordered list of tasks that maps to managed nodes in an inventory.

Task
A reference to a single module that defines the operations that Ansible performs.

Module
A unit of code or binary that Ansible runs on managed nodes. Ansible modules are grouped in collections with a [Fully Qualified Collection Name (FQCN)](https://docs.ansible.com/projects/ansible/latest/reference_appendices/glossary.html#term-Fully-Qualified-Collection-Name-FQCN) for each module.


To create a Playbook you will need a file named "whateveryourdesiredplaybooknameis.yaml" in the direcoty you created for ansible.
This is an example of a test Playbook:

<img width="366" height="244" alt="image" src="https://github.com/user-attachments/assets/a6dad115-2cdd-428a-851d-19c980928408" />

You can run this playbook by running this command:

`ansible-playbook -i inventory.ini whateveryourdesiredplaybooknameis.yaml`

It should return something like this:

<img width="1037" height="710" alt="image" src="https://github.com/user-attachments/assets/09ac04bd-3103-4412-8e0d-1c1eb919ab67" />

Here is a list of what these things mean:

* The names that you give the play and each task. You should always use descriptive names that make it easy to verify and troubleshoot playbooks.

* The “Gathering Facts” task runs implicitly. By default, Ansible gathers information about your inventory that it can use in the playbook.

* The status of each task. Each task has a status of `ok` which means it ran successfully.

* The play recap that summarizes results of all tasks in the playbook per host. In this example, there are three tasks so `ok=3` indicates that each task ran successfully.


Source: https://docs.ansible.com/projects/ansible/latest/getting_started/get_started_playbook.html
