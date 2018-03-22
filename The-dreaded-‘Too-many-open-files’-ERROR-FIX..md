Ok, We know how to:
- Find open files limit per process: `ulimit -n`
- List and Count all opened files by all process: `lsof | wc -l`
- Get maximum open files count allowd: `cat /proc/sys/fs/file-max`

But what if, you need to increase the number of opened files used by a process.
On Ubuntu at least the open files limit for normal users defaults to 1024. So, if you are going to have more than ~1000 simultaneous connections you need to bump this up.

**Solution: Raise open file descriptor limits**

Here’s how to do it on Ubuntu

Open and add the following line.  
`sudo vim /etc/security/limits.conf`

	* soft nofile 16384  
	* hard nofile 16384

The first column describes WHO the limit is to apply for. * is a wildcard, meaning all users. To raise the limits for root, you have to explicitly enter ‘root’ instead of ‘*’.

You also need to edit `sudo nano /etc/pam.d/common-session*` and add the following line to the end:

`session required pam_limits.so`

logout and then back in before you can use the new max limit.
**To test**
Run:  `ulimit -n`
