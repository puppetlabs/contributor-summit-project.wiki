### Merge your three `.pot` files

Now that you have three `.pot` files, it's time to merge them into one.

Run the following rake task:

```
bundle exec rake gettext:merge
```

This command merges all three `.pot` files into one file called `locales/<module-name>.pot`, which overwrites the Ruby file with the same name that you created earlier.

If the above command fails, check for duplicate 'msgid's' inside the `.pot` files.

*If the required gem `msgcat` cannot be found, run the following command prompt to fix an error:*

```
echo 'export PATH="/usr/local/opt/gettext/bin:$PATH"' >> ~/.zshrc
brew link gettext --force
```