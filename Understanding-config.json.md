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

### autofocus_search

`boolean`  
Specify whether to focus the search input on page load.

### share_button

`boolean`  
Specify whether to add share options to the View button. Possible values: boolean

### share_icons

`boolean`  
Add icons to the share options. Requires Font Awesome icons to be enabled.

### hide_extension

`boolean`  
Specify whether to display the file extension (**not recommended**).

### custom_title

Specify a page title, overriding the default *Index of (URL)*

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

Specify whether to wrap the table inside a `table-responsive` class. See [Bootstrap documentation](http://getbootstrap.com/css/#tables-responsive) for details.

### modal_size

`modal-lg|modal-sm`

Specify the size of the viewer modal, requires `enable_viewer` to be enabled. See [Bootstrap documentation](http://getbootstrap.com/javascript/#modals-sizes) for details.