# Frequently Asked Questions

## Why am I getting a 403 error when visiting the `_public` folder?

All files and folders inside `_public` are remapped, hence you should not point your browser to `_public`, but to its parent folder. 

## Why am I getting a 404 error when clicking a link?

You will likely have to specify `RewriteBase`. Open the `.htaccess` file in the root-dir, then uncomment the setting and put the directory name there.

If you run Bootstrap Listr in `/html/files`, this should be `RewriteBase files/`.

## Why are there no Glyphicons displayed when using Bootswatch?

This likely happens when you are serving assets a CDN. Only the default Bootstrap theme is hosted with Glyphicons, for all other themes you must either server assets locally or use a different icon set.

## Why are CDN-hosted assets not protocol-relative URLs?

“Now that SSL is [encouraged for everyone](https://www.eff.org/encrypt-the-web-report) and [doesn’t have performance concerns](https://istlsfastyet.com/), **this technique is now an anti-pattern**. If the asset you need is available on SSL, then **always** use the `https://` asset.” —*Paul Irish* ([via](http://www.paulirish.com/2010/the-protocol-relative-url/))