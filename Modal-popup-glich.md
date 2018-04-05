## "Changes you made may not be saved."- modal popup, while trying to save a post/page.

Appears if you use __Power Builder__ and __Toolset Types's__ fields simultaneously.

_Bouth plugins use __jquery.validate__-plugin._

The solution is, to move __Toolset typese's__ additional rules farther in scripts queue.

```php
add_action( 'admin_enqueue_scripts', 'custom_admin_dequeue', 99 );
function custom_admin_dequeue(){
    
    wp_deregister_script( 'wptoolset-form-jquery-validation-additional' );
    wp_enqueue_script( 'wptoolset-form-jquery-validation-additional', WPTOOLSET_FORMS_RELPATH . '/lib/js/jquery-form-validation/additional-methods.min.js', array( 'wptoolset-form-jquery-validation', 'validation' ), WPTOOLSET_FORMS_VERSION, true );
}
```