# Linux File Permissions

Managing Linux file permissions is essential for confidentiality and the security of documents. File permissions should follow the principle of least privilege, which mandates that people should only have access to the files and permissions that are necessary for their job. Giving unnecessary access increases the security risk associated with the files and user account. In this assignment, I created directories and user groups, then modified the permissions for them. The following guide gives the commands to create users, directories, and groups, and to assign the permissions for each.

### Creating Users
* **useradd (username)** - to add a user
* **passwd (username)** - to create a password

### Creating Directories and Groups
* **groupadd (group name)** - to create a group
* **usermod -aG (group) (username)** - to add a user to a group
* **mkdir /(directory name)** - to create a directory

### Permissions
* **chgrp (group) (directory/file)** - to change the ownership of a directory or file
* **chmod (g or o)(+ or -) (r or w or x) (directory name)** - to change permissions and set flags
> * **'g'** flag changes permissions for the group that the file or directory is associated with
> * **'o'** flag changes permissions for all other users
> * **'+'** adds permissions
> * **'-'** removes permissions
> * **'w'** flag indicates write permissions (the ability to edit the file)
> * **'r'** flag indicates read permissions (the ability to view the file)
> * **'x'** flag indicates execute permissions (the ability to traverse the directory structure)