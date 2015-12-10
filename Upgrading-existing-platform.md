## Upgrading an existing platform to the latest version
If you installed/deployed the platform before 2015 chances are you are running an outdated version. Please follow these steps if you would like to upgrade the platform to the latest version.

### Backup your database
Before making any changes, do a full backup of your database and media files (exercises, responses and evaluations).

### Update the required third-party libraries/applications
It could be you are running an outdated version of certain key elements that are required for Babelium to work properly. Take a look at this updated requirements list and update your software accordingly.

**Minimum requirements:**
* Red5 1.0.2 or newer
* ffmpeg 2.0 / avconv 9.18 or newer
* Adobe Flash player 11.1 or newer
* 2Mbps/512Kbps broadband connection or more


### Clone the latest revision of the platform
Make a clone of the `master` branch of the platform. If you already cloned the repository issue a `pull` command. Some of the files that are used for deploying have changed, and you must update them as well.

**Changes in build.properties** 

```sh
CONFIG_EXPERIMENTAL=false
MEDIA_TOOL_SUITE=avconv
MEDIA_TOOL_HOME=
RED5_URL=rtmp://${WEB_DOMAIN}/${RED5_APPNAME}
```

The `MEDIA_TOOL_SUITE` parameter is used to specify the media tool suite (ffmpeg or avconv) the platform will use. `MEDIA_TOOL_HOME` lets you input a custom absolute path in which the tool resides. If this parameter is left empty, the script will look the executable file in `$PATH`.

The `RED5_URL` parameter should point to the URL that is used to stream videos. If your streaming server is hosted at `example.com` and you use the `vod` application that comes bundled in Red5, this parameter should read: `rtmp://example.com/vod`. If you want all your videos to be tunnelized to HTTP and work in port 80 use `rtmpt://example.com/vod` instead.

**Changes in Config.php**
If you plan to manually update the values in your config file, you should make sure you add the following values to it:

```php
const FFMPEG = 'ffmpeg';
const LIBAV = 'libav';
const LEVEL_240P = 240;		
const LEVEL_360P = 360;		
const LEVEL_480P = 480;		
const LEVEL_720P = 720;
public $mediaToolSuite = self::AVCONV;
public $mediaToolHome = '';
public $wwwroot = http://<your_domain>;
public $streamingserver = 'rtmpt://<your_domain>/<red5_app>'
```

You can use the `LEVEL_###P` constants to specify the encoding resolution used when reencoding the video files. For example, if you wanted a 360P resolution you would write:

```php
public $frameHeight = self::LEVEL_360P;
public $frameWidth16_9 = floor($this->frameHeight*(16/9));
public $frameWidth4_3 = floor($this->frameHeight*(4/3));
```

###Compile the updated version of the platform and export the resources
The platform compilation and build process is the same as before. Just run the ant task in the root folder of the repository to build all the stuff required for the platform.

Don't forget to copy the services to their deployment folder. You will be needing several service files to apply the migrations of the next step.

**Note:** if you used to deploy and copy just the `Main.swf` file, take note that now you also need to copy all the contents of the `modules\` folder.

### Apply the database and data migrations
We have made many changes to the database and the way some files are stored in the system. You can start by taking a look at the contents of the `src/resources/sql/migrations` folder. For most installations, migrations begin at 0028_refactor_user.sql. 

The .SQL migrations have to be applied directly against your existing Babelium database. To do so, connect to your database using a mysql client and issue the following command (replacing the name of the file with the migration number you want to apply):

```sh
mysql> SOURCE {LOCAL_REPOSITORY_DIR}/src/resources/sql/0028_refactor_user.sql
```

The php scripts are applied calling the `migration.php` script from the command-line. The script needs to know your database access credentials, so before starting you must configure the `migrationutils.php` script to point to your current platform's service directory (i.e. `/var/www/babelium/services`). 

```php
if(!defined('CLI_SERVICE_PATH'))
	define('CLI_SERVICE_PATH', '/var/www/babelium/services');
```

Once the script is configured you can launch the migration scripts:

```sh
$ php migration.php migrate -n 0029_refactor_subtitle.php
```

You have to apply all the migrations (beginning with the migration that reflects the current state of your database) in order.

###Deploy the latest version of the API and embeddable player
If you plan to use Babelium from within Moodle you should also upgrade the api and the embeddable player component to their latest versions.

In order to do this, first clone the moodle plugin repository:

```sh
$ git clone git://github.com/babeliumproject/moodle-assignsubmission_babelium.git babelium-moodle-plugins
```

And then copy the API files to your babelium home directory:

```sh
$ cd babelium-moodle-plugins/patches
$ cp -r api <babelium_home>/
```

Next, clone the embeddable player's repository:

```sh
$ git clone git://github.com/babeliumproject/flex-embeddable-player.git babelium-flex-embeddable-player
cd babelium-flex-embeddable-player/
```

Edit the build properties to tell `ant` about your FlexSDK path and the locales you want to compile (see the table below to know what each configuration directive does):

```sh
$ cp build.properties.template build.properties
$ nano build.properties
```

<table>
 <tr><th>Property</th><th>Description</th></tr>
 <tr><td>FLEX_HOME</td><td>The home directory of your Flex SDK installation.</td></tr>
 <tr><td>LOCALE_BUNDLES</td><td>The UI language packs to include when building the platform. All available languages are included by default. To choose only a subset of the languages, write a comma-separated list of locale codes. Locale codes have the following format: <strong>es_ES</strong> (es=Spanish, ES=Spain).</td></tr>
</table>

```sh
ant
cp dist/babeliumPlayer.swf <babelium_home>
```
