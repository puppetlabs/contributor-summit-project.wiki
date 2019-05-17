### Generate the pot file for translation ([Metadata](https://puppet.com/docs/puppet/latest/modules_metadata.html))

This step can be done by running variations of rake tasks that exist and live in [gettext](https://github.com/puppetlabs/gettext-setup-gem).

```
bundle exec rake gettext:metadata_pot
```

This command should result in the creation of a file called `#{module_name}_metadata.pot` (i.e., puppetlabs-accounts_metadata.pot) located within the `locales` folder.

According to the [Puppet Module metadata](https://puppet.com/docs/puppet/latest/modules_metadata.html) page:

> The Forge requires modules to contain the metadata.json file. The Forge uses the metadata to create the module's information page and to provide important information to users installing the module. 

The two fields that will be exposed for localization are `summary` and `description`. 


