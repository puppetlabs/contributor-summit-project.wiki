### Generate the pot file for translation ([Metadata](https://puppet.com/docs/puppet/latest/modules_metadata.html))

This step can be done by running variations of rake tasks that exist and live in [gettext](https://github.com/puppetlabs/gettext-setup-gem).

```
bundle exec rake gettext:metadata_pot
```

This command should result in the creation of a file called `#{module_name}_metadata.pot` (i.e., puppetlabs-accounts_metadata.pot) located within the `locales` folder.

The two fields that will be exposed for localization are `summary` and `description`. 


