# FHSTP_Hashtopolis Wiki

In this manual are the most necessary explanations to use the fork, for more detailed descriptions please visit the [wiki of the master-branch](https://github.com/s3inlc/hashtopolis/wiki).

## Terminology
In this manual and in Hashtopolis itself, we use several terms. So let's make them clear:

* **Agent**: A computer running a Hashtopolis client and Hashcat doing the cracking itself.
* **Hashlist**: A list of hashes saved in the database. Hashlist can be TEXT, HCCAPX or BINARY with most hashlists being the first category.
* **Task**: A specific attack. Every task has a command line defining how Hashcat will be executed. Files can be assigned to a task (wordlists, rules, ...).  


* **Supertask**: A grouped number of subtasks. This task itself is not really a task, it just puts all the subtasks together so they can be viewed as one "whole" task.
* **Subtask**: Is inside a supertask. It has the same properties like a normal task, except that it's priority is only relevant inside the supertask.
* **Keyspace**: Every task has a predefined key space which says how big set of keys will be searched. 
**Important note**: They keyspace shown on the UI is **NOT** indicative of the **ACTUAL** keyspace for a particular attack. To find out more about how the keyspace value is derived please see the hashcat wiki.
* **Chunk**: A chunk is a part of a keyspace assigned to a specific agent. If a chunk times out, it (or its part) will be reassigned to next free agent.
* A**ccess Management**: This manages the access to functions and actions. It is used to apply a fine-grain access management.
* **Groups**: Used to separate hashlists/tasks/agents from each other if needed. It can be used to have separate independent user groups not interfering with each other.


## Setup
### Server
* [Requirements](https://github.com/hashcatfhstp/hashtopolis_fork/wiki/Server-Requirements)  
* [Installation](https://github.com/hashcatfhstp/hashtopolis_fork/wiki/Server-installation)
### Client 
* [Requirements](https://github.com/hashcatfhstp/hashtopolis_fork/wiki/Client-setup)
* [Registration](https://github.com/hashcatfhstp/hashtopolis_fork/wiki/Client-registration)

## Manual
* **Groups**  

Create new Group: Users > Access Management > Create New Permission Group 

Every user and agent can be assigned to one or more groups which denote to which tasks and hashlists he should have access to. The server admin easily can add existing users and agents to groups on the group page. All created users and registered agents automatically get assigned to the default group on creation.

When a new hashlist is created, the creator can select from the groups he is member of, to which the hashlist should belong. All tasks which are created on this hashlist then are also member of this group. Only agents which are member of the according group will get such tasks assigned and are allowed to work on it.

* **User** 
 
Create new User: Users > New User  

Note: New Users will need a Group, groups with the desired permissions for the respective needs of the new use should be prepared.  

* **Hashlists**  

Create a Hashlist: Lists > New hashlist

Note: Only members of the same group as the creator will see the created hashlists

A hashlist, as the name suggests, is a list of hashes, even if there should be only one hash in it. In this table you can see all your hashlists, along with information how many hashes there are and how many of them are cracked. You can also see the hash type and you have some options like deleting the hashlist or importing/exporting pre-cracked hashes. These option allows easy synchronizing between multiple Hashtopolis instances or even between off-line Hashcat instances and Hashtopolis.

Be sure to set correct field separator in Server configuration. The hashlist name and ID are clickable and will get you to hashlist detail page. In there, you can see info on the Hashlist list and current tasks cracking against this hashlist. Clicking on most of the hash counts will take you to view the actual hashes there. Enabling Secret option will allow only trusted agents to crack the hashlist. The option 'Generate wordlist' will take all already cracked hashes, strip the $HEX[] format and save the file as a .txt in your Global files.

If you have some tasks pre-configured, you can see them in the list at the bottom. Checking any of them and clicking the 'Create' button will result in duplicating the pre-conf tasks and turning the copies into regular tasks attached to this hashlist. The priority of these new tasks will be sum of the maximum priority of the regular tasks and the priority of their pre-conf originals.

* Create a Task

* TimeTable

* Task-Presettings



## Supplementary notes
---TODO--- DSGVO 'n Stuff
