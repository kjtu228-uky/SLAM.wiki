## PHP source files
Locate the PHP source files in the src directory of this repository and extract them to a web server. The LTI class library dependency can be installed using [Composer](https://getcomposer.org/): use a command-line interface in the directory where you extracted the PHP source files and run the following command:

`composer install`

## Database tables
The table names may have a prefix (see DB_TABLENAME_PREFIX setting below). The InnoDB database engine is recommended for the tables to ensure support for the integrity constraints.

In addition, the tables used by the LTI class library are used.

**When using a MySQL or SQLite database the required database tables are created automatically when calling the Manage tool consumers page (provided the database user has the CREATE privilege).**

## Configuration
The _config.php_ file needs some configuration to allow SLAM to work. Start by copying the _config-dist.php_ file to _config.php_:

### App-specific Settings
Most of the app-specific settings can be left at their default values, but the following ones need to be/should be changed or reviewed.

* `TOOL_BASE_URL` - The URL at which SLAM will be made available, including the trailing /
* `TOOL_UUID` - A unique uuid. If you are hosting on Linux, you may be able to use the command `uuidgen`. Otherwise, there are sites where you can generate one.
* `DEFAULT_DISABLED` - This value represents the Course Navigation placement in Canvas. If you want SLAM to be enabled in course navigation by default, set this to false.
* `IDLE_TIME` - This value can be adjusted, but it should be set to a value less than 1800000 (30 minutes) to prevent JavaScript issues.

### Database Configuration
* `DB_NAME` - a PDO connection string such as '''mysql:dbname=MyDb;host=localhost''' or '''sqlite:php-rating.sqlitedb'''
* `DB_USERNAME` - the database username with SELECT, INSERT, UPDATE and DELETE privileges for the database tables used by the application
* `DB_PASSWORD` - the password for the database user
* `DB_TABLENAME_PREFIX` - an optional prefix to insert before each table name

(The DB_USERNAME and DB_PASSWORD settings should be left empty for an SQLite database connection.)

### LTI 1.3 Security Settings
* `KID` - This should be a random character string. In Linux you could use `pwgen 16` to get a list of random 16-character strings. Choose one.
* `PRIVATE_KEY` - Instructions for generating an RSA private key in Linux and Windows can be found in the _config-dist.php_ file.

### Canvas API Settings
It is highly recommended to enforce scopes in Canvas. You should not need to adjust the API scope settings; they are here for your review and possible future requirements.

* `API_KEY` - This is a key of length SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_KEYBYTES (32 bytes) that is used to encrypt/decrypt the api_client_secret value and all tokens generated using the api_client_secret, which are stored in the platform settings.

### Dynamic Registration Settings
* `AUTO_ENABLE` - You can automatically enable platforms following Dynamic Registration, but this is not recommended.
* `ENABLE_FOR_DAYS` - If you choose to automatically enable platforms, you can specify how many days they should be enabled for.

## Restrict access
The admin directory is used to manage access to the application; on a production server, therefore, steps should be taken to prevent unauthorised access to this directory. For example, on an Apache web server a _.htaccess_ file with an associated user password file could be used.