### Steps

1. Clone git@github.com:tanarurkerem/DrupalExtensionStarterKit.git Starterkit into a folder named test at the repo root or sites/all/test

2. Remove .git folder<br>
``rm -rf test/.git``

3. Add composer<br>
```cd test
composer install```

4. Update behat.yml
```vim behat.yml
Update url```

5. Run tests
``bin/behat``

### Glossary
#### Tags
* @javascript<br>
runs javascript session (ie selenium driver)
* @api<br>
uses drush api


