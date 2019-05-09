# Internationalizing your Puppet Module

## Setting up

In order to complete this process, you will first need to add the following gems to your Gemfile and update your Rakefile with a new require. 

These gems include the custom rules and cops required: 

### [Prepare Gemfile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#setting-up)

### [Prepare Rakefile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#prepare-rakefile)

### [Install module dependency](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#install-module-dependency)

## Ruby Code

### [Start marking your strings for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Ruby-Code#start-marking-your-strings-for-translation-ruby)

### [Generate the `pot` file for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Ruby-Code#generate-the-pot-file-for-translation-ruby)

## Puppet Code

### [Start marking your strings for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

### [Generate the `pot` file for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

## Metadata
### Generate the `pot` file for translation (Metadata)

This step can be done by running variations of rake tasks that exist and live in gettext.

```
bundle exec rake gettext:metadata_pot
```

This command should result in the creation of a file called #{module_name}_metadata.pot, i.e. puppetlabs-accounts_metadata.pot, located within the locales folder