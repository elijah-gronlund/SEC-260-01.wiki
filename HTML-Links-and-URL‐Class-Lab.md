
<img width="630" height="626" alt="Screenshot 2024-12-09 030405" src="https://github.com/user-attachments/assets/dfabc1f6-0d11-4fef-87c5-d927bb559538" />

### Useful commands 
---
- `mkdir`
This command will create a new directory 
- `cd`
This allows you to change to a new directory 
- `pwd`
This shows where you currently are in the filepath 
- `ls`
lists content of a directory (Files and other directorys)
- `sudo dnf install tree`
Installs the command tree
- `tree`
Shows the structure of a directory (which files/ directories are in which)
- `sudo -i`
Gives sudo permission for multiple commands
- `rm -r Directory_Name`
Recursively deletes files then directory specified asking confirmation each time
- `rm -rf Directory_Name` (**WARNING**)
Recursively deletes files then directory specified without asking permission. 

--- 
- First thing we have to do is create our new file paths, these are going to be the following new paths 
./about

./locations

./locations/Montreal

./locations/Detroit

./locations/Berlin

.locations/Burlington

./specials

- we can make these directories with a simple two lines of code or even 1 for that matter.

`sudo -i && mkdir about && mkdir specials && mkdir locations && cd locations && mkdir Montreal && mkdir Detroit && mkdir Berlin && mkdir Burlington`