New shortcodes can be provided as either site-specific ones (present in `/includes/classes/ShortCodes`) or via another `zc_plugin` (present in the plugin's `catalog/includes/classes/ShortCodes`). The `ShortCodeController` class loads the shortcode handler classes in a manner enabling shortcodes to be overridden:
1. The shortcodes present in `zc_plugins/ZenShortCodes/{current_version}/catalog/includes/classes/ShortCodes`.
2. The shortcodes present in _other_ `zc_plugins`: `zc_plugins/{unique_key}/{plugin_version}/catalog/includes/classes/ShortCodes`.
3. The shortcodes present in `includes/classes/ShortCodes`.

If, for instance, your site contains `includes/classes/ShortCodes/zenprod.php`, it's that shortcode that will be called to handle any `zenprod` shortcodes found.

## Shortcode Class Files
A new shortcode class-file:
1. Uses a filename of `shortcode_name.php`, where `shortcode_name` is the name of the shortcode being provided.
2. Extends the base `ZenShortcode` class:
```php
class shortcode_name extends ZenShortcode
{
    public function __construct()
    {
        $this->register($this);
    }

    public function get(array $parameters): string
    {
        //- Perform any processing of the supplied parameters
        return $output_string;
    }
}
```

## `ZenShortcode` Class Methods
### `register`
This method is used by a shortcode class to 'register' itself to handle the shortcode associated with its filename, used in the shortcode's `__constructor` method.

### `get`
This method supplies the shortcode class with an associative array of any parameters found in a shortcode for which the class is _registered_.  For example, if a shortcode value of `[zenprod id=1 text="Alternate text"]` is found, the `zenprod` shortcode handler is supplied this array:
```php
[
    'id' => '1',
    'text' => 'Alternate text'
]
```
The method returns a `string` containing the formatted information.