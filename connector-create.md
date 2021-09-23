This tutorial walks you through the creation of the DreamFactory Twitter connector using the df-skeleton connector template.

## Clone df-skeleton

The [df-skeleton](https://github.com/dreamfactorysoftware/df-skeleton/) repository provides a starting point for creating your own DreamFactory connectors. Begin by cloning this repository into your local development environment:

```
$ git@github.com:dreamfactorysoftware/df-skeleton.git your-connector-name
```

Replace `your-connector-name` with the desired name of your connector repository. We tend to prefix all DreamFactory-supported connectors with `df-` so we called the Twitter connector repository `df-twitter`. Later in this tutorial you'll integrate the connector into your DreamFactory instance, so consider additionally creating a GitHub repository so you can easily install the connector if your DreamFactory instance is hosted outside of your development environment.

## Install Dependencies

The DreamFactory Twitter connector is used to tweet on behalf of a Twitter account as well as read recent Tweets and replies posted by that account. To perform these tasks we take advantage of a PHP package called [TwitterOAuth](https://github.com/abraham/twitteroauth), authored by [Abraham Williams](https://abrah.am/). We installed twitteroauth into the Twitter connector using the `composer require` command:

```
$ composer require abraham/twitteroauth
```

Thousands of other useful packages exist! For instance it would be trivial to create a connector for sending text messages through DreamFactory thanks to the [twilio-php](https://github.com/twilio/twilio-php) package.

## Modify the Service Provider

Open `ServiceProvider.php` and comment out or delete the events and routes calls found in the `boot()` method since we won't need either for this particular connector: 

```
// Event::subscribe(new EventHandler());

...

// if (!$this->app->routesAreCached()) {
//    include '/opt/dreamfactory/vendor/dreamfactory/df-skeleton/routes/routes.php';
//}
```

TODO: Talk about role of Event (see df-compliance) and the `routes.php` file. The `routes.php` is useful if you want to override DF's default `/api/v2/` prefix.

Next, update the `register()` method's `name`, `label`, `description`, and `group` values. If you do not want to use an existing group you can create a new group. We'll use Social. If you do want to use an existing group you can reference the constant as defined in the [df-core] package's `ServiceTypeGroups` TODO I STOPPED HERE. We don't need middleware for this package so remove the `addMiddleware()` method. At end we will only have boot() and register() methods.

Delete `ExampleMiddleware.php` file. Delete routes.php file. Delete the HTTP folder. Delete `EventHandler.php`. Delete Events and Handlers directories. Delete `Enums` directory. Don't have to remove these files and directories but important to remove references from `ServiceProvider.php`.

If you want your package to be available in DF's OSS instance, you can remove the subscription_required key.

Change `config_handler` to `TwitterConfig` and return `TwitterService`.

Now go to Models and rename `ExampleConfig.php` to `TwitterConfig.php`. Open the file and update the class name to match. Do the same with ExampleService.php.

Open ExampleResource and change to TwitterResource

Change ExampleComponent.php to TwitterComponent.php. Cmoponents are used for your custom functionality.

Open the first templated migration, update `up()` fields to reflect the four configuration fields:

* `twitter_consumer_key`:
* `twitter_consumer_secret`:
* `twitter_oauth_token`:
* `twitter_oauth_secret`:

Leave the increments in place.

If need to create more migrations you'll need to just copy the migration template found in df-skeleton, rename it, because there is presently no CLI tool for generating migrations like you would in a standard Laravel project.

REturning to 2021_06_25_154354_create_twitter_config_table.php, walk through service_id, consumer_key, etc. Be sure to update down() to drop the created table.

## Releasing Your Connector

Finally, don't forget to update the README to describe your new connector!