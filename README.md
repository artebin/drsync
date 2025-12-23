# drsync

Bash script running predefined backups using rsync.  

The backup definitions are stored in ~/.config/drsync.json like below:
```
{
  "timestamp": "2025-12-22T14:42:30Z+0100",
  "backups": [
    {
      "name": "MyBackup",
      "log_file": "/media/user/some/path/MyBackup.log",
      "source_directory": "/home/user",
      "target_directory": "/media/user/some/path/user",
      "last_run_timestamp": "",
      "last_run_duration": ""
    }
  ]
}
```

The user adds a new entry in the configuration file and edit the file with the XDG text editor:  
`$drsync -ea MyBackup`

Then the backup can be started with:  
`$drsync -b MyBackup`

I started this script as a pet project for playing with jq & JSON schemas and bash completion but it is quite useful in the end.
The script registers bash completion as first run, so it is required to restart the terminal to get the autocompletion working.

## Usage

```
Usage: drsync [-he] [-l BACKUP_NAME] [-a BACKUP_NAME] [-b BACKUP_NAME]
       drsync SOURCE_DIRECTORY TARGET_DIRECTORY [LOG_FILE]

Options:
  -h	Help
  -e	Edit configuration file
  -l	List backups
  -a	Add a backup
  -b	Run a backup
```
