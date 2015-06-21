*Work in progress*

## general

### rootdir

Default path to the folder containing the files accessible in your Browser. The default is set to `./_public/`. Please note that the root directory is omitted from the URL.

### dependencies

`cdn|local|pack`

Specify whether to load third-party resources locally or from CDN.

### locale

Specify the default language, e.g. `en_US` for English or `de_DE` for German

### text_direction

`ltr|rtl`

Set the text direction for the `locale` to left-to-right (default) or right-to-left.

### enable_sort

`boolean`

Specify whether clicking the table head will sort the corresponding column. Additional Javascript libraries will be loaded when set to `true`.

### enable_viewer

`boolean`

Specify whether to load certain files into a [Bootstrap Modal](http://getbootstrap.com/javascript/#modals). Additional Javascript libraries will be loaded when set to `true`. 

### enable_search

`boolean`

Specify whether to add a search input to filter contained files and folders. Additional Javascript libraries will be loaded when set to `true`.

### enable_highlight

`boolean` 
 
Specify whether to add a syntax highlighter for the viewer modal. Additional Javascript libraries will be loaded when set to `true`.

### auto_highlight

`boolean`

By default, source code isn't highlighted in the viewer modal, but requires the user to press a button. This setting enables auto-highlighting. Can be slow with huge syntax.

*2.1 and later*

### autofocus_search

`boolean`

Specify whether to focus the search input on page load.

### share_button

`boolean`

Specify whether to add share options to the View button. Possible values: boolean

### share_icons

`boolean`

Add icons to the share options. Requires Font Awesome icons to be enabled.

### hide_dotfiles

`boolean`

Specify whether to display “dot files”, can be overridden in [`ignored_files`](#ignored_files).

*2.1 and later*

### `virtual_files`

This reads [special JSON files](https://github.com/idleberg/Bootstrap-Listr/wiki/Virtual-files) to embed cloud-hosted media from Flickr, SoundCloud, Vimeo and YouTube abd treats them like regular files. Requires the viewer modal to be [enabled](#enable_viewer).

*2.2 and later*

### hide_extension

`boolean`

Specify whether to display the file extension (**not recommended**).

### custom_title

Specify a page title, overriding the default *Index of (URL)*

### read_chunks

`boolean`
Specify whether to use [`readfile_chunked()`](http://teddy.fr/2007/11/28/how-serve-big-files-through-php/) to read files

*2.0.6 and later*

## assets

Location of assets when dependencies are loaded via CDN, can be absolute or relative.

## bootstrap

### fluid_grid

`boolean`

Specify whether the page is wrapped in a `container` or `container-fluid`. See [Bootstrap documentation](http://getbootstrap.com/css/#overview-container) for details.

### table_style

`table-hover|table-striped|table-bordered|table-condensed`

Specify basic styling of the table. See [Bootstrap documentation](http://getbootstrap.com/css/#tables) for details.

### breadcrumb_style

Specify the breadcrumb style, if available. Bootstrap does not offer alternate styles, but some themes do (e.g. `breadcrumb-inverse`).

### responsive_table

`boolean`

Specify whether to wrap the table inside a `table-responsive` class. See [Bootstrap documentation](http://getbootstrap.com/css/#tables-responsive) for details.

### sticky_footer

`boolean`

Specify whether to show the file summary in a sticky footer at the bottom of your page, rather than in the table footer.

*2.2 and later*

### modal_size

`modal-lg|modal-sm`

Specify the size of the viewer modal. Requires `enable_viewer` to be enabled. See [Bootstrap documentation](http://getbootstrap.com/javascript/#modals-sizes) for details.

### button_primary

`btn-default|btn-primary|btn-success|btn-info|btn-warning|btn-danger|btn-link`

Specify style of the primary button in the viewer modal. Requires `enable_viewer` set to `true`. See [Bootstrap documentation](http://getbootstrap.com/css/#buttons-options) for details.

### button_default

`btn-default|btn-primary|btn-success|btn-info|btn-warning|btn-danger|btn-link`

Specify style of the default button in the viewer modal. Requires `enable_viewer` set to `true`. See [Bootstrap documentation](http://getbootstrap.com/css/#buttons-options) for details.

### button_highlight

`btn-default|btn-primary|btn-success|btn-info|btn-warning|btn-danger|btn-link`

Specify style of the highlight button in the viewer modal. Requires `enable_viewer` and `enable_highlight` set to `true`. See [Bootstrap documentation](http://getbootstrap.com/css/#buttons-options) for details.

### column_name

Specify the width of the file-name column. See [Bootstrap documentation](http://getbootstrap.com/css/#grid-responsive-resets) for details.

### column_size

Specify the width of the file-size column. See [Bootstrap documentation](http://getbootstrap.com/css/#grid-responsive-resets) for details.

### column_age

Specify the width of the file-date column. See [Bootstrap documentation](http://getbootstrap.com/css/#grid-responsive-resets) for details.

### input_size

Specify the size of the search form. Requires `enable_search` set to `true`. See [Bootstrap documentation](http://getbootstrap.com/css/#forms-control-sizes) for details.

### tablerow_folders

`active|success|info|warning|danger`

Specify the style of folder table-rows. See [Bootstrap documentation](http://getbootstrap.com/css/#tables-contextual-classes) for details.

### tablerow_files

`active|success|info|warning|danger`

Specify the style of file table-rows. See [Bootstrap documentation](http://getbootstrap.com/css/#tables-contextual-classes) for details.

### theme

Specify a Bootstrap theme. Supports [Bootswatch](https://bootswatch.com/) and [M8tro](http://idleberg.github.io/m8tro-bootstrap/) themes.

### icons

`glyphicons|fontawesome|fa-files`

Specify an icon font. Additional assets will be loaded when using [Font Awesome](http://fontawesome.io/).

### fontawesome_style

`fa-lg|fa-2x|fa-3x|fa-4x|fa-5x|fa-border|fa-fw`

Specify styles appended to Font Awesome icons. Requires `icons` set to `fontawesome` or `fa-files`. See [Font Awesome documentation](http://fontawesome.io/examples/) for details.

## viewer

Specify which file types will be available in the viewer modal. There are currently five different kinds of modals available.

### alt_load

Source code and text files are injected by JavaScript. By default, the modal will show once the file is loaded. However, since this might cause a delay for very large files, you can enable `alt_load`. This will immediately show the viewer modal and then wait for the file to be loaded.

*2.1 and later*

## highlight

### theme

Specify a theme for the [Highlight.js](https://highlightjs.org/). Requires assets to be loaded from CDN.

## keys

### dropbox

Specify the app key for your Dropbox saver dropin. See the [Dropbox documentation](https://www.dropbox.com/developers/dropins/saver) for details.

*Prior to version 2.2, this option was name `dropbox_app`*

### google_analytics

Specify the user ID for Google Analytics.

## icons

### ios_version

`7|8`

Depending on the specified iOS version, different icon-sizes will be used. See [this documentation](https://developer.apple.com/library/mac/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html) for details.

### metro_tile_color

Specify the tile's background color, ommit the leading hash-symbol (`ff0000`, not `#ff0000`)

## opengraph

Specify [OpenGraph](http://ogp.me/) tags for your site.

## columns

Specify which table columns will be displayed by default.

## ignored_files

`array`

An array of files and folders that will be excluded from the directory view.

## hidden_files

`array`

*2.1 and later*
An array of files and folders that will be hidden from the directory view. Press the Alt-key to reveal those.<button type="button" class="btn btn-xs btn-danger">button</button>