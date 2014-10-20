``*Work in progress*

## general

### rootdir

Default path to the folder containing the files accessible in your Browser. The default is set to `./_public/`

### dependencies

Specify whether to load third-party resources locally or from CDN. Possible values: `local`, `cdn`

### locale

Not yet (fully) supported, but here you will be able to specify the default language, e.g. `en_US`

### text_direction

Specify text direction for `locale`. Possible values: `ltr`, `rtl`

### enable_sort

Specify whether clicking the table head will sort the corresponding column. Additional Javascript libraries will be loaded when set to `true`. Possible values: boolean

### enable_viewer

Specify whether to load certain files into a [Bootstrap Modal](http://getbootstrap.com/javascript/#modals). Additional Javascript libraries will be loaded when set to `true`. Possible values: boolean

### enable_search

Specify whether to add a search input to filter contained files and folders. Additional Javascript libraries will be loaded when set to `true`. Possible values: boolean

### autofocus_search

Specify whether to focus the search input on page load. Possible values: boolean

### share_button

Specify whether to add share options to the View button. Possible values: boolean

### hide_extension

Specify whether to display the file extension (**not recommended**). Possible values: boolean

### custom_title

Specify a page title, overriding the default *Index of (URL)*