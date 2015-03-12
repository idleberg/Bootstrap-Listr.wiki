# Frequently Asked Questions

## Why am I getting a 403 error when visiting the `_public` folder?

All files and folders inside `_public` are remapped, hence you should not point your browser to `_public`, but to it's parent folder. 

## Why am I getting a 404 error when clicking a link?

You will likely have to specify `RewriteBase`. Open the `.htaccess` file in the root-dir, then uncomment the setting and put the directory name there.

If you run Bootstrap Listr in `/html/files`, this should be `RewriteBase files/`.