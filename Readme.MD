Logrotate is a way to handle the file sizes which keeps on growing, thereby preventing the disks reaching 100% utilization. 

There are many options available to users about the usage of this tool.

Lets discuss one of the most important aspect in logrotate utility-

create permission owner group + postrotate command
When a create option is used to rotate the log files, the file is renamed to another file. When this happens, the service keeps inserting logs to 
the newly created file. The postscript parameter is used to send the signal to service to create another file and start writing to this file. 

For example, lets say nginx has access.log. We have used a create command in the logrotate conf along with postrotate. This means that the 
logrotate utility will first rename the file to access.log.1 and then postrotate command should be used to send a kill signal. This lets the nginx 
service know that it needs to create one more file named access.log and write to other file. If create command is used without sending the signal, 
the service wont have a way of knowing that it needs to use the new file. 

Here comes the concept of inode. 
In linux, filesystems have their own inode tables which maintains the details of all files in linux. The renaming of file doesnt change 
the inode value of access.log.1, so, the service is still pointing to this file and the service continues to write to the new file. 
When kill signal is sent, the service finds out that it needs to write to a new file with new inode value and starts writing there. 

If kill signal is not sent, the inode value doesnt change for the file. Service logs in access.log.1 which is then renamed to 
access.log.2, then access.log.3 and so on until the file is removed/deleted. Here lies the problem. Even though the file got deleted,
the inode is still present and it takes up the space in the disk. Soon this reaches 100% and stalls the services.

Hence, create parameter should never be used without sending the signal to services.
