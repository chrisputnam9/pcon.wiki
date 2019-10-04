# Usage:

    pcon <method> (argument1) (argument2) ... [options]

    ----------------------------------------------------------------------------------------------------
    | METHOD                   | INFO                                                                  |
    ----------------------------------------------------------------------------------------------------
    | backup                   | Backup a file or files to the configured backup folder                |
    | create                   | Create a new PHP console tool - interactive, or specify options       |
    | help                     | Shows help/usage information.                                         |
    | install                  | Install a packaged PHP console tool                                   |
    | package                  | Package a PHP console tool - interactive, or specify options          |
    | update                   | Update an installed PHP console tool                                  |
    | version                  | Output version information                                            |
    ----------------------------------------------------------------------------------------------------
    To get more help for a specific method:  pcon help <method>

    ----------------------------------------------------------------------------------------------------
    | OPTION                   | TYPE         | INFO                                                   |
    ----------------------------------------------------------------------------------------------------
    | --allow-root             | (boolean)    | OK to run as root                                      |
    | --stamp-lines            | (boolean)    | Stamp output lines                                     |
    | --verbose                | (boolean)    | Enable verbose output                                  |
    ----------------------------------------------------------------------------------------------------
    Use no- to set boolean option to false - eg. --no-stamp-lines
    Less common options are hidden.  Use --verbose to show ALL options.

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
