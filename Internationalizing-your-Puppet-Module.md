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

### [Start marking your strings for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/Ruby-Code#start-marking-your-strings-for-translation-ruby)

### [Generate the `pot` file for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/Intl-izing-your-Module:-Ruby-Code#generate-the-pot-file-for-translation-ruby)

Now that you have decorated the code you should run the below command in order to generate the .pot file:

```
bundle exec rake gettext:pot
```

This command should result in the creation of a file called #{module_name}.pot, i.e. puppetlabs-accounts.pot, within the locales folder. Once this file is generated make sure to examine it and check for any duplicates as these can cause error's further down in the code when we merge the separate .pot files.




## Puppet Code

### Start marking your strings for translation (Puppet)
### Generate the `pot` file for translation (Puppet)

## Metadata
### Generate the `pot` file for translation (Metadata)

