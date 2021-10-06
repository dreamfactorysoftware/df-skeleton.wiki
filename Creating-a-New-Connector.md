This tutorial walks you through the creation of the DreamFactory Twitter connector using the df-skeleton connector template.

IMPORTANT: For tutorial need to repeatedly ask user to update namespace.

## Clone df-skeleton

The [df-skeleton](https://github.com/dreamfactorysoftware/df-skeleton/) repository provides a starting point for creating your own DreamFactory connectors. Begin by cloning this repository into your local development environment:

```
$ git@github.com:dreamfactorysoftware/df-skeleton.git your-connector-name
```

Replace `your-connector-name` with the desired name of your connector repository. We tend to prefix all DreamFactory-supported connectors with `df-` so we called the Twitter connector repository `df-twitter`. Later in this tutorial you'll integrate the connector into your DreamFactory instance, so consider additionally creating a GitHub repository so you can easily install the connector if your DreamFactory instance is hosted outside of your development environment.

## Updating the Composer File and Installing Dependencies

Next you'll want to update the `composer.json` file and install any dependencies you plan on using within the connector logic. Open `composer.json` and search for all case-independent instances of `skeleton`, replacing them with `twitter` (be sure your replacement text adheres to the casing). You'll also probably want to update the author credits, support links, license, and anything else relevant to your specific connector.

The DreamFactory Twitter connector is used to tweet on behalf of a Twitter account as well as read recent Tweets and replies posted by that account. To perform these tasks we take advantage of a PHP package called [TwitterOAuth](https://github.com/abraham/twitteroauth), authored by [Abraham Williams](https://abrah.am/). We added TwitterOAuth to the df-twitter connector using the `composer require` command:

```
$ composer require abraham/twitteroauth
```

Thousands of other useful packages exist! For instance it would be trivial to create a connector for sending text messages through DreamFactory thanks to the [twilio-php](https://github.com/twilio/twilio-php) package.

## Modify the Service Provider

A service provider bootstraps the package, initializing the various classes required to run the package inside your Laravel application. 

Open `ServiceProvider.php` and comment out or delete the events and routes calls found in the `boot()` method since we won't need events nor custom routes either for this particular connector: 

```
// Event::subscribe(new EventHandler());

...

// if (!$this->app->routesAreCached()) {
//    include __DIR__ . '/../routes/routes.php';
//}
```

Next, update the `register()` method's `name`, `label`, `description`, and `group` values. If you do not want to use an existing group you can create a new group. We'll use Social. If you do want to use an existing group you can reference the constant as defined in the [df-core](https://github.com/dreamfactorysoftware/df-core/) package's ServiceTypeGroups class. We don't need middleware for this package so remove the `addMiddleware()` method and associated reference in the `boot()` method. The only remaining methods should be `boot()` and `register()`.

If you are releasing your connector under an OSS license, you can remove the `subscription_required` key.

## Adding Configuration

In the `ServiceProvider` class' `register()` method you'll see a reference to the `ExampleConfig` class. This class is responsible for managing the connector's configuration data (credentials, etc). Rename the `ExampleConfig` reference to `TwitterConfig` and then rename the `ExampleConfig.php` file in the `Models` directory to match (while you're at it, open this newly renamed file and update the class definition name accordingly). You'll additionally want to rename the class reference at the top of `ServiceProvider` from:

```
use DreamFactory\Core\Skeleton\Models\ExampleConfig;
```

to:

```
use DreamFactory\Core\Twitter\Models\TwitterConfig;
```

Now open `TwitterConfig.php`. The `$table` property identifies the name of the database table used to manage the connector's configuration data. Change the value from `db_example` to `twitter_config`. We'll return to this database table in the next section.

In the `$fillable` array you'll see a reference to `is_example`. This is just a placeholder for configuration properties beyond the required `service_id`, `label`, and `description`. We'll want to replace `is_example` with four new properties, including:

* `consumer_key`:
* `consumer_secret`:
* `oauth_token`:
* `oauth_secret`:

With these fields added, the `$fillable` array will look like this:

```
protected $fillable = [
    'service_id',
    'label',
    'description',
    'consumer_key',
    'consumer_secret',
    'oauth_token',
    'oauth_secret'
];
```

Next remove the `is_example` entry from the `$casts` array. You'll use the `$casts` array whenever there is a need to convert the type of configuration value. For instance you might want to cast a value passed from a checkbox to `true` and therefore would cast it to `boolean` in the `$casts` array. In the case of `df-twitter` we won't need to cast anything beyond `service_id` and so you can remove the `is_example` entry. After removing the entry the `$casts` array will look like this:

```
protected $casts = [
    'service_id' => 'integer',
    'is_example' => 'boolean'
];
```

Next scroll down to the `prepareConfigSchemaField` method. This method defines what fields will be presented in the connector's configuration interface, identifying the label, type, description, and whether the field is required. You'll want to leave `label` and `description` intact since they're required, and then add entries for `consumer_key`, `consumer_secret`, `oauth_token`, and `oauth_secret`. Once complete the following `case` statements will be added to the `switch` block:

```
case 'consumer_key':
    $schema['label'] = 'Twitter Consumer Key';
    $schema['type'] = 'text';
    $schema['description'] =
        'Your Twitter API Consumer Key';
    break;
case 'consumer_secret':
    $schema['label'] = 'Twitter Consumer Secret';
    $schema['type'] = 'text';
    $schema['description'] =
        'Your Twitter API Consumer Secret';
    break;
case 'oauth_token':
    $schema['label'] = 'Twitter OAuth Token';
    $schema['type'] = 'text';
    $schema['description'] =
        'Your Twitter API OAuth Token';
    break;
case 'oauth_secret':
    $schema['label'] = 'Twitter OAuth Secret';
    $schema['type'] = 'text';
    $schema['description'] =
        'Your Twitter API OAuth Secret';
    break;
```

Save these changes and next we'll create the connector service.

## Creating the Database Table

Each DreamFactory instance is backed by a system database that contains a variety of configuration settings used not only for general platform operation but also for each connector. For instance the `sql_db_config` table contains (encrypted) credentials for each database-backed API, in addition to any other database-specific settings. We'll want to create a table to securely house the Twitter credentials. Open the `database` folder and you'll find two migration files: `2019_08_12_125323_create_example_table.php` and `2019_08_12_130653_db_is_example.php`. Rename the former file to `2019_08_12_125323_create_twitter_config_table.php` (updating the date doesn't matter although feel free to use today's date if you'd like), and then open it and scroll down to the `Schema::create` method invocation:

```
Schema::create(
     'db_example',
     function (Blueprint $t) use ($onDelete) {
         $t->increments('id');
         $t->integer('service_id')->unsigned();
         $t->foreign('service_id')->references('id')->on('service')->onDelete('cascade');
         $t->string('label')->nullable();
         $t->text('description')->nullable();
         $t->timestamp('created_date')->nullable();
     }
);
```

We'll update this to create a table suitable for storing the Twitter configuration:

```
Schema::create(
  'twitter_config',
  function (Blueprint $t) use ($onDelete) {
    $t->integer('service_id')->unsigned()->primary();
    $t->foreign('service_id')->references('id')->on('service')->onDelete('cascade');
    $t->string('consumer_key');
    $t->string('consumer_secret');
    $t->string('oauth_token');
    $t->string('oauth_secret');
  }
);
```

Next update the `down()` method to delete the `twitter_config` table should the migration be rolled back:

```
public function down()
{
  Schema::dropIfExists('twitter_config');
}
```

Save the changes and then delete the `2019_08_12_130653_db_is_example.php` since we won't be making any additional changes to the database at this time.

## Adding the Service

This is where the HTTP endpoints are handled.d Open and see handleGET(), handlePOST(), etc.

If want to add another URL like /api/v2/twitter/admin, need to add resource to the $resources array. Each resource references a file found in the Resources directory. For instance if you open ExampleResource.php you'll see handleGET() method.This will be called when the client calls /api/v2/{service_name}/example. You can change `example` to anything you'd like by updating the RESOURCE_NAME constant. We're not going to use additional resources for this initial release, so we'll remove the $resources array and the Resources directory.

In the `ServiceProvider` class' `register()` method you'll see a reference to the `ExampleService` class constructor. This constructor accepts the connector's configuration data that's stored in the DreamFactory system database (more about this later).

Change `config_handler` to `TwitterConfig` and return `TwitterService`, and then rename the class reference and path found at the top of `ServiceProvider` from:

```
use DreamFactory\Core\Skeleton\Services\ExampleService;
```

to:

```
use DreamFactory\Core\Twitter\Services\TwitterService;
```

## Creating the Resource

Open `ExampleResource` and change to `TwitterResource`

Change ExampleComponent.php to TwitterComponent.php. Cmoponents are used for your custom functionality.


### Creating the Component

Next we'll create a component that contains the logic called by the service endpoints (handleGET() and handlePOST()). Copy Components/ExampleComponent.php to Components/TwitterComponent.php. Don't forget to update the namespace from DreamFactory\Core\Skeleton\Component to DreamFactory\Core\Twitter\Component.



Create a `public` $connection class property.

Create a __construct() method.

Create a method called getTweets($tweetsNumber). This will retrieve tweets previously posted to the account.

Create a postTweet() method.

### TwitterService

Return to handleGET() and handlePOST()

### Adding df-twitter to composer.json

Add df-twitter references to your test DreamFactory installation's composer.json.

Maybe add a note about reference a local repo in your composer.json file.

A resource can extend multiple parent classes, including BaseRestResource, BaseSystemResource, ReadOnlySystemResource.

Talk about how can encrypt/decrypt the data like we do for other packages.

## Install the Package

Although the df-twitter package can't do anything yet, we should be able to load it into a test DreamFactory instance and navigate to the Twitter connector creation screen.

## Additional Cleanup

There are a number of other files and directories that are useful for various connector implementations, however for this Twitter-specific tutorial we won't need many of them. Note you aren't strictly required to remove these files and directories, however it's important to remove any references from `ServiceProvider.php`. That said if you do want to keep your repository nice and tidy then delete the following items:

* `ExampleMiddleware.php` 
* `routes.php`
* The `HTTP` folder. 
* `EventHandler.php`. 
* The `Events` and `Handlers` directories. 
* `Enums` directory. 

## Releasing Your Connector

Finally, don't forget to update the README to describe your new connector!