## Lab 02

- Name: Abhinay Mekala
- Email: mekala.36@wriht.edu

## Part 1 Answers

 

Command to SSH to AWS instance:
```
[ssh -i 2350.pem ubuntu@13.216.155.23]
```

## Part 2 Answers

1. `chmod u+r bubbles.txt`
    - Means: Add read permission for the user (owner)of bubbles.txt.
    - Assessment: only owner can read it.if owner already finished reading, nothing changes.safe 
	              and typical for text files.
2. `chmod u=rw,g-w,o-x banana.cabana`
    - Means: Only having permission user read or write,
	          g-w remove write from group 
			  o-x remove execute from others 
    - Assessment: only, user can read and edit but not execute.
	               The group can't write anymore, and others can'tests
				   execute. Good for restricting unwanted edit/execution
				   
3. `chmod a=w snow.md`
    - Means: set all(user,group,others) permission to write only.
             This removes read and execute permission for everyone.	
    - Assessment: Highly unusual and impractical. the file can be modified by anyone but not read or executed.
	              most user won't be able to even open the file likely a mistake 
4. `chmod 751 program`
    - Means: 7 user = rwxcomes to user read write and execute.
             5 group= r-x group can read and execute, but not write.
	         1 others= --x others can only execute 		 
    - Assessment: The user maintains full control,group members can run and inspect it,others can only run it with out reading the source 
5. `chmod -R ug+w share`
    - Means: R apply changes recursively to share all files/ inside it.
              ug+w add write permission for user and group
	- Assessment: ensures both owner and group can modify everything under share.
                  
## Part 3 Answers

1. Command to create new user: sudo adduser newuser
2. Path to new user's home directory: /home/newuser
3. Evaluate if `ubuntu` can add files to new user's home directory: it can't do defult no
4. Command to switch to new user:su - newuser
5. Command(s) to go to new user's home directory:cd
6. Evaluate if new user can add files to user's home directory:/home/ubuntu
7. Command to return to `ubuntu` user: exit
8. Command to return to `ubuntu` home directory: cd/home/ubuntu

## Part 4 Answers

1. Command(s) to create group named `squad` and add members:
2. Command(s) to add `ubuntu` & user to group `squad`:
3. Command(s) to allow `squad` to view the `ubuntu` user's home directory contents:
4. Command(s) to modify `share` to have group ownership of `squad`:
5. Describe your tests and commands with the user account:
6. Describe the full set of permissions / settings that enable the user to make edits:

## Part 5 Answers

For each, write the command used or answer the question posed.

1. Command(s) to make file using `sudo`: sudo touch madewithsudo.txt
2. Command(s) to make file with `root`: echo 'hello'
3. Describe / compare ownership and permissions of files: sudo: Files made with sudo: Owned by root,
 unless you explicitly change ownership with chown. 
 Permissions typically -rw-r--r-- (read/write for owner root, read-only for others).

Files made as root: Also owned by root with similar permissions.

Key difference: Technically none in terms of ownership/permissions — both end up root-owned. The difference is how you created them (temporarily as ubuntu with sudo vs directly as root).
4. Which account can do what actions? (Type Y or N in columns)

Contents inside of `share`
| Account   | Can View  | Can Edit  | Can Change Permissions    |
| ---       | ---       | ---       | ---                       |
| `root`    |    y      |    y      |   y                        |
| `ubuntu`  |     y     |     y     |    N                       |
| `BOB`     |     Y     |      Y    |     N                      |

`madewithsudo.txt`
| Account   | Can View  | Can Edit  | Can Change Permissions    |
| ---       | ---       | ---       | ---                       |
| `root`    |    y      |    y      |    y                       |
| `ubuntu`  |    y      |    N      |    N                       |
| `BOB`     |    Y      |    N      |    N                       |

5. Command(s) to modify permissions:chmod u+x filename 
6. How to give user account `sudo`:sudo usermod -aG username 

## Citations

To add citations, provide the site and a summary of what it assisted you with.  If generative AI was used, include which generative AI system was used and what prompt(s) you fed it.
