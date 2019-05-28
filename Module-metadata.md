### Generate the pot file for translation ([Metadata](https://puppet.com/docs/puppet/latest/modules_metadata.html))

To generate a `pot` file, run a rake task that exists and lives in [gettext](https://github.com/puppetlabs/gettext-setup-gem).

```
bundle exec rake gettext:metadata_pot
```

This command creates a file called `#{module_name}_metadata.pot` (puppetlabs-accounts_metadata.pot) located inside the `locales` folder.

The Forge requires modules to contain the metadata.json file. The Forge uses the metadata to create the module's information page and to provide important information to users installing the module. For more information, see [Puppet module metadata](https://puppet.com/docs/puppet/latest/modules_metadata.html).

The two fields that will be exposed for localization are `summary` and `description`. 


