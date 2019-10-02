# Usage:

    pcon <method> (argument1) (argument2) ... [options]

    ----------------------------------------------------------------------------------------------------
    | METHOD                   | INFO                                                                  |
    ----------------------------------------------------------------------------------------------------
    | create                   | Create a new PHP console tool - interactive, or specify options       |
    | package                  | Package a PHP console tool - interactive, or specify options          |
    | backup                   | Backup a file or files to the configured backup folder                |
    | help                     | Shows help/usage information.                                         |
    | install                  | Install a packaged PHP console tool                                   |
    | update                   | Update an installed PHP console tool                                  |
    | version                  | Output version information                                            |
    ----------------------------------------------------------------------------------------------------
    To get more help for a specific method:  pcon help <method>

    ----------------------------------------------------------------------------------------------------
    | OPTION                   | TYPE         | INFO                                                   |
    ----------------------------------------------------------------------------------------------------
    | --console-abstract-path  | (string)     | Path to console_abstract.php                           |
    | --update-check-hash      | (binary)     | Whether to check hash of download when updating        |
    | --update-version-url     | (string)     | URL to check for latest version number info            |
    | --backup-age-limit       | (string)     | Age limit of backups to keep- number of days           |
    | --backup-dir             | (string)     | Default backup directory                               |
    | --install-path           | (string)     | Install path of this tool                              |
    | --stamp-lines            | (boolean)    | Stamp output lines                                     |
    | --step                   | (boolean)    | Enable stepping points                                 |
    | --timezone               | (string)     | Timezone - from http://php.net/manual/en/timezones.    |
    | --update-auto            | (int)        | How often to automatically check for an update (seconds, 0 to disable)|
    | --update-last-check      | (string)     | Formatted timestap of last update check (UTC)          |
    | --verbose                | (boolean)    | Enable verbose output                                  |
    ----------------------------------------------------------------------------------------------------
    Use no- to set boolean option to false - eg. --no-stamp-lines

# Config File
Options can be set in config. Options in config will be overridden by those passed by flags.

Config file with default values will be generated on first run of script.  Some values will be
updated by the script, for example, update_last_check.

**Sample:**

    {
        "backup_age_limit": "30",
        "backup_dir": "/home/user/.pcon/backups",
        "console_abstract_path": "/home/user/dev/pcon/src/console_abstract.php",
        "install_path": "/usr/local/bin",
        "stamp_lines": "",
        "step": "",
        "timezone": "US/Eastern",
        "update_auto": "86400",
        "update_check_hash": "",
        "update_last_check": "2019-01-01 00:00:00 GMT",
        "update_version_url": "https://raw.githubusercontent.com/chrisputnam9/pcon/master/README.md",
        "verbose": ""
    }
