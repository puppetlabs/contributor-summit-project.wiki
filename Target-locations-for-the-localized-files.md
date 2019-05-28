## Where to put the `.po` file

After the localization of the `.pot` file is done, put it in the `<module-name>\locales\locale-id` folder and name it `<module-name>.po`.

![](https://github.com/puppetlabs/contributor-summit-project/blob/modules-i18n/Puppet-Module-L10n.png)

For example: 

Before localization:

[puppetlabls-mysql.pot](https://github.com/puppetlabs/puppetlabs-mysql/blob/master/locales/puppetlabs-mysql.pot)

After localization:

[puppetlabs-mysql.po](https://github.com/puppetlabs/puppetlabs-mysql/blob/master/locales/ja/puppetlabs-mysql.po)

## What about README.md?

Puppet Forge looks in `<module-name>/readmes` for `README_<locale-id>.md` if the browser language is not set to English. It will fallback to the default version if the corresponding non-English version is not found.

For example, the README.md from puppetlabs-mysql gets localized and then goes here:

puppetlabs-mysql/readmes as README_ja_JP.md