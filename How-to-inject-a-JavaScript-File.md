There are many examples and tutorials on how to use `wp_enqueue_script`, but for this purpose, just know that it is the basic way to inject a JavaScript file into your WordPress website. You can call `wp_enqueue_script` in a theme or plugin.

`wp_enqueue_script` has a few parameters:
* name of the script (aka the handler)
* URL of the script
* Array of dependencies (i.e jQuery)
* Version Number
* Whether to load in the footer

### Example
You want to include some JavaScript (jQuery) in your child theme. The file is located in your child theme's directory, in a sub directory you called `js`. Your JavaScript file is named `myJS.js`.

In your child theme's `function.php` you would write code similar to the following:

```
function enqueue_my_js_file() {
    wp_enqueue_script( 'my-js-file', get_stylesheet_directory_uri() . 'js/myJS.js', array( 'jquery' ), '1.0', false );
}
add_action( 'wp_enqueue_scripts', 'enqueue_my_js_file', 10 );
```

In the above code we ran an action which enqueued `myJS.js`, made sure it loaded after jquery, and not in the footer of the site.

If in your file you have anything that logs to the console, you should see it show up next time you refresh.

