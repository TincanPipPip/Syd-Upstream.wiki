Get hash salt via Terminus:
```
terminus drush **SITE**.dev -- ev 'return getenv("DRUPAL_HASH_SALT")'
```