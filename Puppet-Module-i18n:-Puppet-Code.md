### Start marking your strings for translation (Puppet)

In order to decorate Puppet Code, you will be using a tool called `puppet-lint` which in this case fulfills much of the same role as RuboCop. When run, it will track down any and all instances where decoration is required and output them to you in a simple format.

Much like with `RuboCop`, `puppet-lint` can't attempt to autocorrect the violations if the `–fix` flag is added to the command, although it will not work on interpolated strings.

*At this point in time, **only warning and fail methods are supported**, all others will have to be manually tracked down.*

### Generate the `pot` file for translation (Puppet)

This step can be done by running variations of rake tasks that exist and live in [gettext](https://github.com/puppetlabs/gettext-setup-gem).

```
bundle exec rake generate_puppet_pot
```

This command should result in the creation of a file called `puppet.pot` within the `locales` folder, as with the Ruby file. Make sure to check for duplications.