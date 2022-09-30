In this lab, we continued exploiting the MS17-010 vulnerability. However, today we simply put the Metasploit commands into a text file, instead of entering them manually. This could be very convenient when you want to run an attack multiple times, and only enter the commands once. It also could be convenient for making a complicated attack much simpler.

## Specifications for Text File
* Name the file and save it in an easily accessible location
* Ensure that it is a .rc file

Enter the following commands, one per line:
* **use (full name of exploit)**
* **set (any parameters needed)**
* **exploit**

## On Kali Console:
* **cd (to where your file is stored)**
* **msfconsole -q -r (name of text file)**
> * **-q** flag opens Metasploit quietly
> * **-r** flag sets the name of the resource, which is the text file that you created