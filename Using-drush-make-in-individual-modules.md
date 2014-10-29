A number of Drupal contributed modules, including many released by NuCivic, have more complex requirements than can be captured in a .info file or checked for by the standard module install process.

Including a [.make file](https://www.drupal.org/project/drush_make) with a module allows the module developer to specify specific module versions, include modules from alternative sources (like GitHub) and specify which branch or commit to use, or specify a patch to apply to the module once downloaded.

Make files are generally built from recursively, starting from a full Drupal distribution. If you've downloaded a single module that requires drush make and want to build/enable it:

* Make sure you have [drush](https://github.com/drush-ops/drush) installed and running from your command line
* Download the module to your folder of choice - usually /sites/all/modules/contrib
* Move to the root directory of your Drupal instance and type:

```drush make --no-core sites/all/modules/contrib/data_workflow/data_workflow.make```

...modifying the path to match your module's location. All the requirements should be downloaded to their correct locations, and you can now enable the module.