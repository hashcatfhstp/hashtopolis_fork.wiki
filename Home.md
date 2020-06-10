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

* **Tasks**  

Create a Task: Task > New Task

In this form, you can define a new task (it can be pre-configured). Every task needs to have a name, it's REALLY a good idea to keep names organized once you have many of them. The command line entered is not the actual final command line, it will be enriched with more parameters which is the reason you can't use them here (as the form informs you). Also the server config sets a list of blacklisted characters which are not allowed to be used to prevent some command line executions. An example of command line would be: -a 0 #HL# words.txt, provided that you would check words.txt in the table on the right (read below). Finally, Choose an existing hashlist or a pre-configured task.

Following are some tweaking parameters:

The chunk size instructs Hashtopolis, how big chunks should it dispatch to agents, time-wise. This means that more powerful agents will be given larger chunks of key-space compared to less powerful ones, but they should take about the same time. This is achieved by benchmarking the agents prior to giving them chunks.

Next option is the status timer. This defines, how often should an agent report to the server during task cracking. Also you can select which benchmarking type should be used. Generally it's recommended to use the new 'Speed Test' which is also the default selection if set on the config. Only in some cases (big salted lists) it's better to use the 'Runtime Benchmark' type.

The `Small Task` allows to set that only one agent can be assigned to this task at the same time. This is recommended for tasks which are very small and quickly are finished by a single agent and others don't need to waste time in benchmarking it.

You also can set if a task should only be assigned to cpu only agents for specific reasons.

If you have already uploaded something into Global files, you see another table on the right with every file in the system. If you want to use any of those files for this task, check the box next to the item you wish to use. 7-Zip archives when added will show the file extention as ".???" Hashtopolis does not know the name of the file inside of the archive so you must use the file name inside the archive in the task command line. Example: `Wordlist.7z` contains the file `Wordlist.txt` the command line will need to be manualy changed from `Wordlist.???` to `Wordlist.txt`.  

Favorite or complex parameters can be saved as templates in the `Command line` area.

* **TimeTable** 

TimeTable: Config > Server > Time Management

Administrators can moderate the assignment of tasks and activation of agents via a time management function.

By simply clicking on the desired time windows, they can be made available (green) or prohibited (red). Created tasks are distributed as soon as a green time window is reached and are automatically paused as soon as it is left. The waiting tasks are distributed and processed in the order in which they were created. Ranking is possible by selecting higher priority when creating a task or by the administrator in the task overview - the higher this value is, the earlier the task is assigned (default priority is 1).



## Supplementary notes  

Recommendations for **GDPR** compliant processing of hashlists:

* If sensitive hashlists are to be processed, users should be assigned their own group without additional members so that other users cannot view the created lists.

* The server-agent infrastructure should definitely support HTTPS by using certificates.

* Hashtopolis servers and agents should be operated with dedicated users. Their home directories should be restricted to prevent access from other users because hashlists are stored in them.  

* The owner of the hashlists should be informed on whose infrastructure they are being processed.

If the recommendations are followed, both hashlists and crack results are only accessible to members of the respective group in Hashtopolis, including of course system administrators. During transmission, they are secured with TLS 1.3 and with UNIX permissions on the systems.