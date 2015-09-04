## Upgrading an existing platform to the latest version
If you installed/deployed the platform before 2015 chances are you would like to upgrade it to include the latest changes. These are the steps you must follow to do so.

### Apply the database and data migrations
We have made many changes to the database and the way some files are stored in the system. You can start by taking a look at the contents of the `src/resources/sql/migrations` folder. For most installations migrations begin at 0028_refactor_user.sql. 

The .SQL migrations you have to apply directly against your existing Babelium database. To do so, connect to your database using a mysql client and then issue the following command (replacing the name of the file with the migration number you want to apply):

```sh
mysql> SOURCE {LOCAL_REPOSITORY_DIR}/src/resources/sql/0028_refactor_user.sql
```

The php scripts are applied calling the `migration.php` script from the command-line. This scripts needs to know database access credentials, so before beginning you must configure the `migrationutils.php` script to point to your current platform's service directory (i.e. `/var/www/babelium/services`). 

```php
if(!defined('CLI_SERVICE_PATH'))
	define('CLI_SERVICE_PATH', '/var/www/babelium/services');
```

Once the script is configured you can launch the migration scripts:

```sh
$ php migration.php migrate -n 0029_refactor_subtitle.php
```

You have to apply all the migrations (beginning with the migration that reflects the current state of your database) in order for the upgrade to work.

###Compile the updated version of the platform and export the resources
The platform compilation and build process is the same as before. Just run the ant task in the root folder of the repository to build all the stuff required for the platform. 

**Note:** if you used to deploy and copy just the `Main.swf` file you know need to copy all the content of the `modules\` folder too.