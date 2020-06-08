# Forget Me Not

## An automatic backup script that can't be forgotten

### Introduction

A year ago I took the call we all hate to take - a dead hard drive without a decent backup.  The system was configured for nightly automatic backups.  The operator stopped changing tapes two weeks before the failing hard drive corrupted the files system.  It's a dichotomy.  An easy backup doesn't seem important to the user.  If it's important, then it should take more of their time.  If it takes too much time, then it's too much trouble.  Users don't understand the importance of backups -- until it's too late. However, regardless who lost the data - both the innocent and the guilty lose.  On the way back from the tense trip to the site, I decided it was time to write a backup nagging system.  The goals of the system are
simple -- make backups easy to perform and very hard to forget.  My solution is the following two script files: _CheckNBack.sh_ and _ForgetMeNot.sh_. _CheckNBack.sh_ automatically creates an archive from a root crontab entry and ForgetMeNot nags the users when things are not right.

Together the two scripts guard against operator negligence.  They inform both the operator and their supervisor of potential catastrophes caused by those easily forgotten tape drives.  _CheckNBack.sh_ verifies a tape is in the drive.  It e-mails the supervisor if it isn't. It verifies the tape has been changed.  It e-mails the supervisor if it hasn't.  It verifies the tape is readable after the backup is complete. It e-mails the supervisor if it isn't.  _ForgetMeNot.sh_ keeps
the entire site informed.  When a user logs into the system, they know the status of the previous backup.  If there is a problem with the backup, you can even disable user login until the problem is resolved.  That will certainly get their attention if not their affection.  _ForgetMeNot.sh_ also displays the system date and time.  Why?  _CheckNBack.sh_ is executed from cron at night.  The correct date and time is very important -- especially with a data base management systems without transaction logging.  A backup performed while the data base in flux is almost as bad as no backup at all.

### Types of Backups

_CheckNBack.sh_ and _ForgetMeNot.sh_ focus on user data.  Backups can be classified as system backups or data backups.  System backups are byte-by-byte copies of a file system, partition, or complete hard drive.  A system backup, at the least, must archive the special character block devices from the system.  Also, a good system backup should include some type of recovery disk with the archive.  Cpio is useful for system backups. UNIX V Release 4 also has a utility, volcopy, that can perform system backups.  Most commercial backup programs can also perform system backups. System backups should be done regularly, but not necessarily nightly. Data backups archive the user data files.  Every multi-user system should
have a daily data backup.  A data backup can be as simple as copying data files to a floppy to a several GIG tape backup.  Again, the main distinction between a data backup and a system backup is that the system backup creates recovery disks, includes the system configuration files, and includes the character block device files.  _CheckNBack.sh_ only
performs data backups.

You can use any number of backup schemes to perform either a system or data backup.  Backup schemes are generally grouped as full, incremental, or differential.  A full backup archives all files from the source directory.  Incremental and differential backups archive only modified or new files.  What is the difference between a differential and incremental backup?  How they determine what files have changed.  An incremental backup compares the hard drive with the archived files on any type of backup.  Its starting point is any backup -- full or incremental. A differential backup compares the hard drive with the last full backup. Differential backups archive all changed files since the last full backup.

While not as safe as a full backup, differential backups are safer than incremental backups.  You can restore a system with your last full backup and any good differential backup even if you have a few bad tapes. However, one lost incremental tape is a catastrophe.  The lost incremental tape is the only source for the changes between the previous tape and next tape.  Worse than the lost data, the hard drive is restored to an unknown state.  The restored image does not reflect the system on any given day if you restore with a missing incremental tape.  That is not the case with a differential archive.  It may be dated, but it is an image of the system at a given time.  Unfortunately, it is very easy to lose an archive: a bad tape, a tape lounging in the drive for weeks, or the wrong tape at the wrong time.  _CheckNBack.sh_ only creates full backups.  You can modify the script to perform another backup scheme; however, I will leave it up to you to change the script.  Tar is too frail for me to recommend either incremental or differential backups.

### tar and cpio

_CheckNBack.sh_ uses tar to perform the backup.  It is a good choice for data backups because some versions of tar support automatic compression. While tar does not completely verify the archive, it does perform minimal checksums when the archive is read back.  If the archive is valid, then the sum of the tar header variable, chksum , for each file entry in the directory, always equals 0.

While tar is my personal tool of choice, it is important to remember its limitations.  Many versions of tar cannot archive symbolic links. For example, prior to the release of Open Server 5.0, the SCO version of tar did not archive symbolic links.  Now it stores the source file name when it archives a linked file.  However, it does not store the actual data.  Make sure you are archiving actual data and not merely file names. Many version of tar cannot archive empty directories.  Also, tar can only store 17 levels of nesting in the archive.  Even with less than 17 levels of nesting, you can still get in trouble with file names -- the maximum length of a file name is only 99 characters.

While _CheckNBack.sh_ does not use cpio, cpio does have several advantages over tar.  These advantages make it the tool of choice for system backups.  It can backup the device files.  Path names can be longer than tar; cpio allows 1024 characters compared to the 99 character limit of tar.  You can calculate the checksum value for a cpio archive and then compare the result with sum -r.  This is better validation than the directory checksum of tar.  However, cpio doesn't handle multi-volume Irwin tape archives.  Cpio requires multi-volume archives to be all the same size.  Irwin tape drives have an effective size that fluctuates from tape to tape.

### Compression

_CheckNBack.sh_ uses compression when it is safe.  Some tar implementations can automatically compress the archive.  When the latest version of SCO tar creates an archive with the C switch (instead of the c switch), it flags an archive as compressed.  It does not automatically compress but flags the archive as compressed; you must manually compress the files beforehand. The C switch places a compressed flag in the tar header.  The flag indicates tar should pipe the archive through uncompress when extracting. Compress creates a major problem for general distribution scripts like
_CheckNBack.sh_; compress silently breaks the file linkage.  If _CheckNBack.sh_ used the compress utility, it would break the linkage on any linked file that it touched -- an unneeded surprise for any SA trying to restore a system on a Saturday night.

The GNU version of tar can also compress its archive.  It pipes the archive through gzip.  This does not break symbolic links.  It is simple to use -- add the z switch to the tar command. The GNU version of tar uses gzip for legal reasons.  The GNU version of tar could actually use compress because compress can pipe stdin and stdout like gzip.  However, several
of compression algorithms contained in the UNIX compress command are patented by IBM and UNISYS.  These algorithms preclude compress being distributed under the GNU license; therefore, GNU uses gzip.

Compression saves tape, but loses reliability.  A compressed archive with a bad block is usually useless.  Data loss is compounded by compression. _CheckNBack.sh_ uses compression on a GNU system, but does not use compression on others.  You can disable the compression feature of _CheckNBack.sh_ even on a GNU system.  Set GNU=NO in the configuration file, _CheckNBack.cfg_. Doing so only only turns compression off -- even on a GNU system.

### cron

_CheckNBack.sh_ is designed to execute from cron.  You should always submit the _CheckNBack.sh_ job as root.  This prevents any problem with file permissions. It also guarantees the job will execute on any system.  Only root can
submit a cron job if cron.deny or cron.allow do not exist in the crontab directory.  Also, do not submit the cron job by editing the crontab file manually.  Manual changes to the crontab do not take effect until reboot. Many UNIX systems are not rebooted often.  Submit your backup with "crontab -e".  This submits the it immediately.  Add "15 0 * * * CheckNBack"
to the root crontab.  This will run the backup every morning at 12:15 A.M.  Please note, _ForgetMeNot.sh_ requires the nightly backup to always finish the next day, so on most systems, you should start the backup right after midnight.

### Installation

You should create a directory to store the _CheckNBack.sh_ and _ForgetMeNot.sh_ files. Any directory will do.  There are three stock e-mail templates that are mailed to the supervisor in the event of a problem: noread.txt, numdiff.txt, and tchange.txt. Noread.txt is sent if _CheckNBack.sh_ cannot read the archive it created.  Numdiff.txt is sent if the number of archived files are different than the current number of files in the data directory. Tchange.txt is sent when the operator has not changed the tape from the day before.  Customize these messages to suite your needs.

The configuration file is _CheckNBack.cfg_.  It can be stored in /etc/default, the _CheckNBack.sh_ work directory, or any other directory you select.  Set the variable, configdir, to your choice in both scripts.  _CheckNBack.cfg_ holds the configuration information for both _CheckNBack.sh_ and _ForgetMeNot.sh_.  The variable, GNU, indicates whether the system is a GNU system that can generate compressed tar archives.  The option, NOCHECK, is used to prohibit ForgetMeNot from checking on a particular weekday.  If the backup fails, the NOLOGIN parameter prevents the user from logging into the system.  Naturally, this feature is disabled for the root account.  BACKUPDIR is the top data directory.  The destination device is stored in BACKUPDEVICE.  You may disable both _CheckNBack.sh_ and _ForgetMeNot.sh_ by setting the DISABLE variable to YES. The work directory for both scripts is contained in CBDIR.  If you wish to display the system date and time when you user logs into the system, set VERIFYDATE to YES.  E-mail is sent to the designated backup supervisor indicated with BACKMGR.  This should not be the operator, but the operator's supervisor.

Every user's .profile should be modified to execute ForgetMeNot.  The
lines that must be added to the user's .profile are:
ForgetMeNot

`if [ ! ?# -eq 4 ]`

	`then echo "Login not allowed." `

	`exit`

`fi`

The script files, _CheckNBack.sh_ and _ForgetMeNot.sh_, can be located in the work directory or placed in /bin or /usr/bin.  CheckNBack.man and ForgetMeNot.man should be loaded into the local man page directory.

### Conclusion

_CheckNBack.sh_ and _ForgetMeNot.sh_ have limitations: it does not perform system backups, the archive is not byte-by-byte verified, device files are not archived, and _CheckNBack.sh_ only supports compression on a GNU system. However, used together they can be useful tools.  Let's not take anymore of the dreaded gone-because-it-was-forgotten phone calls from our users.


