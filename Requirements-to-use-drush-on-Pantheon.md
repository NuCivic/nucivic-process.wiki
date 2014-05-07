In order to use drush commands with pantheon an extra step is required. We must have a **settings.php** file present in the repo to fool drush into believing we are accessing a commonly configured drupal site. This creates quite a dilema because a clean drupal installation creates this **settings.php** file and is usually setup to be ignored by the vcs in the **.gitignore** file.

The way that i deal with it is using a trick from acquia's **settings.php** file:

```php
$settings_local = DRUPAL_ROOT . '/' . conf_path() . '/settings.local.php';
if (file_exists($settings_local)) {
    include $settings_local;
}
```

This way we can have our own local settings present in a **settings.local.php** file. A more than adequate template for our **settings.local.php** file can be something like this:

```php
$databases = array (
  'default' => 
  array (
    'default' => 
    array (
      'database' => 'usaid_local',
      'username' => 'root',
      'password' => 'givemeaplaceto',
      'host' => '127.0.0.1',
      'port' => '3306',
      'driver' => 'mysql',
      'prefix' => '',
    ),
  ),
);

$base_url = 'http://127.0.0.1:8888';

$update_free_access = FALSE;
$drupal_hash_salt = '';
ini_set('arg_separator.output',     '&amp;');
ini_set('magic_quotes_runtime',     0);
ini_set('magic_quotes_sybase',      0);
ini_set('session.cache_expire',     200000);
ini_set('session.cache_limiter',    'none');
ini_set('session.cookie_lifetime',  2000000);
ini_set('session.gc_divisor',       100);
ini_set('session.gc_maxlifetime',   200000);
ini_set('session.gc_probability',   1);
ini_set('session.save_handler',     'user');
ini_set('session.use_cookies',      1);
ini_set('session.use_only_cookies', 1);
ini_set('session.use_trans_sid',    0);
ini_set('url_rewriter.tags',        '');
```

**IMPORTANT:** Create the settings.local file previous of running a drupal install, this way you can avoid drupal creating it's own and messing up with your setup.