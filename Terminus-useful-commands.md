### Get Hash Salt from dev
```
terminus drush **SITE**.dev -- ev 'return getenv("DRUPAL_HASH_SALT")'
```

### Import config
```
terminus drush **site**.**env** -- cim
```