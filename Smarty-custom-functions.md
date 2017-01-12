Here are some custom smarty functions that are used in the Subrion CMS smarty templates.

## {ia_add_js}
To include js code into template's code `{ia_add_js}` function is used.

```js
{ia_add_js}
	$('.add-js-example').html('ia_add_js smarty function example');
{/ia_add_js}
```

The code is injected between opening and closing tags.  
If you use braces (`{` and `}`) within the js code, you should wrap the code inside the braces with whitespaces, newlines, or tabs:

```js
{ia_add_js}
	$('.add-js-example').click(function() {
		$(this)
			.show()
			.html('ia_add_js smarty function exmaple.');
	});
{/ia_add_js}
```

## {ia_print_js}

To include js file into template's code `{ia_print_js}` function is used.

```smarty
{ia_print_js files="intelli/intelli.new,_IA_URL_plugins/newplugin/js/newfile"}
```

`files` parameter is used to specify one or multiple js files to be included. 

The file names use `subrion_folder/js/` path by default and should be input without '.js' extension. 
*E.g.* the code below will include `subrion_folder/js/intelli/intelli.new.js` file:

```smarty
{ia_print_js files="intelli/intelli.new"}
```

The file names should be separated with commas if multiple files are used. 

```smarty
{ia_print_js files="intelli/intelli.new,admin/newfile"}
```

If you need to specify a custom path `_IA_URL_` prefix is used (`_IA_URL_` will be replaced with `subrion_folder`).  
*E.g.* the code below will include `subrion_folder/packages/newpackage/js/newfile.js`

```smarty
{ia_print_js files="_IA_URL_packages/newpackage/js/newfile"}
```

If you need to print a custom javascript file that's placed in a current template folder `_IA_TPL_` prefix is used (`_IA_TPL_` will be replaced with `subrion_folder/templates/current_template/js/`).  
*E.g.* the code below will include `subrion_folder/templates/segin/js/apps.js`

```smarty
{ia_print_js files="_IA_TPL_apps"}
```