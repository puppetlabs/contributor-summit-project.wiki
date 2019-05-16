> As an **Independent software developer**, I want **to make my Puppet module output in another language** so that **non-English speaking customers can use my module too**.

This document takes you through the steps on how to internationalize your Puppet Module.

![](https://github.com/puppetlabs/contributor-summit-project/blob/modules-i18n/Puppet-Module-i18n.png)

## Setting up

### [Prepare Gemfile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#setting-up)

### [Prepare Rakefile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#prepare-rakefile)

### [Install module dependency](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#install-module-dependency)

## Ruby Code

### [Start marking your strings for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/1.-Puppet-Module-i18n:-Ruby-Code#start-marking-your-strings-for-translation-ruby)

### [Generate the `pot` file for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/1.-Puppet-Module-i18n:-Ruby-Code#generate-the-pot-file-for-translation-ruby)

## Puppet Code

### [Start marking your strings for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

### [Generate the `pot` file for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

## Metadata

### [Generate the `pot` file for translation (Metadata)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Metadata#generate-the-pot-file-for-translation-metadata)

## [Producing a single `pot` file for Localization](https://github.com/puppetlabs/contributor-summit-project/wiki/Producing-a-single-%22.pot%22-file-for-localization)

## Localization

One place you can submit your `pot` file for localization is [Transifex](https://www.transifex.com/).

Create an account, then a project folder. Make sure you specify that your module is an open source project. There is no charge for hosting your source content.

Upload your `.pot` file and specify what language to translate it to.

You can request community-sourced localization.

The translator will have to create an account on Transifex in order to contribute to the localization of your `.pot` file. 

## Post-localization

After your content localization has completed, you can download it, rename it as `<your-module-name>.po`, and then put it in the locales folder.

`your-module-name/locales/locale-id/your-module-name.po`