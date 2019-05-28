> As an **independent software developer**, I want **to make my Puppet module output in another language** so that **non-English speaking customers can use my module too**.

![](https://github.com/puppetlabs/contributor-summit-project/blob/modules-i18n/Puppet-Module-i18n.png)

This document takes you through the following steps:

## 1. Setting up

[Prepare Gemfile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#setting-up)

[Prepare Rakefile](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#prepare-rakefile)

[Install module dependency](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Setting-up#install-module-dependency)

## 2. Produce the .pot file from your Ruby code 

[Mark your strings for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/1.-Puppet-Module-i18n:-Ruby-Code#start-marking-your-strings-for-translation-ruby)

[Generate the `pot` file for translation (Ruby)](https://github.com/puppetlabs/contributor-summit-project/wiki/1.-Puppet-Module-i18n:-Ruby-Code#generate-the-pot-file-for-translation-ruby)

## 3. Produce the .pot file from your Puppet code

[Mark your strings for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

[Generate the `pot` file for translation (Puppet)](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-Module-i18n:-Puppet-Code#start-marking-your-strings-for-translation-puppet)

## 4. Produce the .pot file from metadata.json

[Generate the `pot` file for translation (Metadata)](https://github.com/puppetlabs/contributor-summit-project/wiki/Module-metadata#generate-the-pot-file-for-translation-metadata)

## 5. Produce a single .pot file

[Produce a single `pot` file before Localization](https://github.com/puppetlabs/contributor-summit-project/wiki/Produce-a-single-%22.pot%22-file-for-localization)

## 6. Ready for Localization

[Getting that .pot file Localized](https://github.com/puppetlabs/contributor-summit-project/wiki/Puppet-module-Localization)

Also, [README.md](https://github.com/puppetlabs/contributor-summit-project/wiki/Localize-README.md)

## 7. Name your localization file 

After your file localization is complete, download and rename it as `<your-module-name>.po`, and then put it in the `locales` folder.

`your-module-name/locales/locale-id/your-module-name.po`
