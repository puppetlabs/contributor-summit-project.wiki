# Internationalizing your Puppet Module

## Setting up

In order to complete this process, you will first need to add the following gems to your Gemfile and update your Rakefile with a new require. 

These gems include the custom rules and cops required: 

### Prepare Gemfile

```
gem "puppet-lint-i18n"
gem "rubocop-i18n"
gem "rubocop-rspec"

```
### Prepare Rakefile

Also, update your Rakefile with a new require. 

```
puppet_pot_generator/rake_tasks

```

### Install module dependency 

You will also need to install a module called [puppetlabs-translate](http://github.com/puppetlabs/puppetlabs-translate) by adding it to fixtures file and then declaring it within the metadata, examples of which can be seen below. This does all the clever things such as generate a `pot` file based on the decorated strings that you have within the module.

fixtures.yml: 

```yaml
fixtures:
  repositories:
    "translate": "https://github.com/puppetlabs/puppetlabs-translate"

```

## Ruby Code

### [Start marking your strings for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Ruby-Code#start-marking-your-strings-for-translation-ruby)

### [Generate the `pot` file for translation (Ruby)](
https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Ruby-Code#generate-the-pot-file-for-translation-ruby

## Puppet Code

### Start marking your strings for translation (Puppet)
### Generate the `pot` file for translation (Puppet)

## Metadata
### Generate the `pot` file for translation (Metadata)

