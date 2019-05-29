### Merge your three `.pot` files

Now that you have three `.pot` files, it's time to merge them into one.

Run the following rake task:

```
bundle exec rake gettext:merge
```

This command merges the information stored inside all three `.pot` files into one, said file being the one previously created for the decorated ruby strings. 

If the above command fails, check for duplicate 'msgid's' inside the `.pot` files.

*If the required gem `msgcat` cannot be found, run the following command prompt to fix an error:*

```
echo 'export PATH="/usr/local/opt/gettext/bin:$PATH"' >> ~/.zshrc
brew link gettext --force
```