### Requirements

- Drush 8.x
- Local AMP stack setup (e.g. LAMP, MAMP, XAMPP etc)
- Composer
- Node.js
- Terminus

### Installation

- Create your local project root folder, and run:
## Basic Syd

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <label> 7260affc-993e-449c-aa6f-4840045fc73c
```

e.g.

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- untitled "Un.Titled" 7260affc-993e-449c-aa6f-4840045fc73c
```

## Syd Spektrix
```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <label> f283407f-99b2-43cf-b684-df81927a7a8b
```

e.g.

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- untitled "Un.Titled" f283407f-99b2-43cf-b684-df81927a7a8b
```

- From the Pantheon dashboard open the dev url (`Visit Development Site`)
- Install Drupal as normal, saving login info to a new TClients Site
- On your local machine run:
```
terminus drush <site_name>.dev -- config-set "system.site" uuid "c5930f40-0328-4218-bf9e-6ab7c21a210b" -y
terminus drush <site_name>.dev -- cim -y
```
e.g.
```
terminus drush untitled.dev -- config-set "system.site" uuid "c5930f40-0328-4218-bf9e-6ab7c21a210b" -y
terminus drush untitled.dev -- cim -y
```
- On the site, rebuild user permissions when prompted
- Once complete, change the site to run on `Git` mode from the Pantheon dashboard
- Get the repo url and clone to your local machine
- Create `<root>/sites/default/settings.local.php` & update `<root>/sites/development.services.yml` adding the code from [here](https://github.com/TincanPipPip/Syd-Upstream/wiki/D8-Local-development)
- [Get the Hash Salt from Pantheon](https://github.com/TincanPipPip/Syd-Upstream/wiki/Terminus-useful-commands) and add to `settings.local.php`
- Run from your root directory:
```
git update-index --assume-unchanged sites/development.services.yml 
```
- Download the DB from Pantheon, import locally
