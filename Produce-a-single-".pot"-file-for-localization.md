### Merge your three `.pot` file's

Now that you have your three `.pot` files, it's time to merge them into one:

**Do the following at the command prompt to fix an error if the required gem `msgcat` cannot be found:**

```
echo 'export PATH="/usr/local/opt/gettext/bin:$PATH"' >> ~/.zshrc
brew link gettext --force
```

Now run this rake task:

```
bundle exec rake gettext:merge
```

This command should result in the information stored within all three `.pot` files being merged into one, said file being the one previously created for the decorated ruby strings. 

If the above command fails, your first step should be checking for duplicate 'msgid's' within the `.pot` files.