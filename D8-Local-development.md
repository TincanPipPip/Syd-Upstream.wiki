## Settings.local.php
```php
<?php

$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';
$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;

$settings['cache']['bins']['page'] = 'cache.backend.null';
// Drupal < 8.8
//$settings['cache']['bins']['render'] = 'cache.backend.null';
// Drupal > 8.8
//$settings['cache']['bins']['render'] = 'cache.backend.memory';
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';

$databases['default']['default'] = array (
  'database' => '', // db name
  'username' => '', // username
  'password' => '', // password
  'prefix' => '',
  'host' => 'localhost',
  'port' => '3306',
  'namespace' => 'Drupal\\Core\\Database\\Driver\\mysql',
  'driver' => 'mysql',
);

$settings['hash_salt'] = '';

ini_set('error_reporting', E_ERROR);

require_once DRUPAL_ROOT . '/modules/contrib/devel/kint/kint/Kint.class.php';
if (class_exists('Kint')){
  // Set the maxlevels to prevent out-of-memory. Currently there doesn't seem to be a cleaner way to set this:
  Kint::$maxLevels = 3;
}
```
**Note:** Ensure you place the correct `['hash_salt']` from `settings.php`

## Development.services.yml
```yml
# Local development services.
#
# To activate this feature, follow the instructions at the top of the
# 'example.settings.local.php' file, which sits next to this file.
parameters:
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```
**Note:** Ensure you `git update-index --assume-unchanged <path-to>/development.services.yml` locally to prevent the settings staying in the repo