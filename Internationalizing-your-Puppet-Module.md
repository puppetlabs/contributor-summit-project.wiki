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
### Start marking your strings for translation (Ruby)

Starting with Ruby code, you are going to use Rubocop to aid you with string decoration. As you have included the gems, they will be enabled by default. 

Run Rubocop and it will return all your rule violations which will point you in the right direction for string decoration.

The rubocop run can be altered by adding certain flags to it, the primary ones being `-a` which will cause it to attempt to autocorrect the decorations and `--display-cop-names` which will cause additional information regarding the exact cop/rule that the code has violated.

*At this point in time, only warn and error methods are supported, all others must be located manually.*

```
# Standard Run
bundle exec rake rubocop
# Autofix Run
bundle exec rake rubocop:auto_correct
 
# Additional Information Run
bundle exec rubocop lib --display-cop-names

```

Some examples of decorated code can be seen below, with the original line shown above it:

```
# Simple String
raise ArgumentError, "Unmatched double quote"
raise ArgumentError, _('Unmatched double quote')
 
# Concatenated String
raise ArgumentError, "Unmatched " + "double quote"
raise ArgumentError, _('Unmatched double quote')
 
# Interpolated String
raise ArgumentError, "Unmatched double quote: #{str.inspect}" if garbage
raise ArgumentError, _('Unmatched double quote: %{str_inspect}') % { str_inspect: str.inspect } if garbage
 
# Multiline String
raise ArgumentError, "Unmatched " \
                     "double quote"
raise ArgumentError, _('Unmatched double quote')

```

### Generate the `pot` file for translation (Ruby)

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

