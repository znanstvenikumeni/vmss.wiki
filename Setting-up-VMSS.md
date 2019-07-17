# Requirements
## Web servers and PHP
* VMSS is developed on nginx using PHP 7.3.1 and certain features require the usage of PHP 7.3 or newer.
* VMSS should work on other web servers if URL rewriting is properly configured (on nginx, use try_files to point requests to index.php)
* VMSS partially won't work on PHP versions prior to PHP 7.3 and they aren't officially supported.
## Databases
* VMSS uses PDO and standard SQL queries, so it should work on any PDO-supported SQL database. We suggest using MariaDB or PostgreSQL.

# Setting up VMSS
If you've satisfied all the requirements, git clone this repository in a web-accessible directory and set the .config.json file to match your configuration requirements. 

This should make VMSS able to communicate with your database and work properly - however - VMSS currently can't set the database up for itself.

This means you'll need to create the required tables yourself. However, at this moment, the database is everchanging and there's a chance that the SQL code included in the source won't create all the required tables. If that happens, please open an issue here.

# You're done
For more info about actually using VMSS as an admin or developer, see other pages on this wiki.


