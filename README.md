# Bash Backup Automation

I practiced file backups and task scheduling as part of my IBM Data Engineering studies. This portfolio project applies those skills to a backup demo using sample CSV files.

## Project goal

Select recently modified files from a source directory and save them in a compressed `.tar.gz` archive in a separate backup directory.

## Tools

- Linux and Bash for scripting
- `tar` for creating and inspecting compressed archives
- `cron` for scheduling jobs

## What I learned

While testing the lab script, I found that the installed copy was owned by `root` and my user could not execute it. I checked the permissions with `ls -l` and updated them so the script could run under my user account.


## Lab results

I completed this project as part of my IBM Data Engineering studies. In the Linux lab, I ran the Bash script manually and generated a compressed `.tar.gz` backup. I also verified that `backup.sh` was installed in `/usr/local/bin/` and fixed a permission issue so my user could execute it.

I configured a `crontab` entry to practice scheduling the backup. This project gave me hands-on experience with Bash scripting, file permissions, archive creation, and task scheduling on Linux.

![Manual backup test in the IBM Linux lab](15-executable.jpg)
