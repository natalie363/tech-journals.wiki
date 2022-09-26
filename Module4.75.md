# Linux File Permissions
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