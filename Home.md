Welcome to the wiki for the Zen Cart Shortcodes!

This _encapsulated_ plugin provides an easy way for you to interject links to your site's products and categories within
1. Category descriptions
2. Product descriptions
3. Articles created using [News Box Manager v3](https://www.zen-cart.com/downloads.php?do=file&id=2264)
4. EZ-Pages' HTML content (starting with v1.1.0)

The shortcode links are converted (using `zen_href_link`) to actual links when viewed on your site's storefront, making use of whatever formatting you're using for those links.

## Available Shortcodes
### `zenprod`:  Create a link for a product
Note:
1. `use_image`, `image_width` and `image_height` parameters were added for v1.1.0 of the plugin.

Usage:
```
[zenprod id=xx {text="link text"} {href_only=false|true} {use_image=false|true} {image_width=xx} {image_height=yy}]
```
where
- `id=xx` is **required**.  The `xx` value identifies the ID of the associated product.
- `text="link text"` is _optional_.  If supplied, the `link text` replaces the product's name in the generated anchor link. It's ignored if `href_only=true` or `use_image` is included!
- `href_only=false|true` is _optional_.  If not supplied or set to `false`, the shortcode generates a full anchor link; otherwise, the shortcode generates _only_ the link.
- `use_image` is _optional_. If supplied, a full anchor link uses the product's image as the anchor's text; the image's title is the product's name.
- `image_width` is _optional_ and used only if `use_image` is true. The value provides the width to apply to the image; if not specified, the width uses the small-images' configured value.
- `image_height` is _optional_ and used only if `use_image` is true. The value provides the height to apply to the image; if not specified, the width uses the small-images' configured value.

Using the Zen Cart demo products as an example:

- `[zenprod id=1]` creates `<a href="https://example.com/index.php?main_page=product_info&amp;products_id=1">Matrox G200 MMS</a>`.
- `[zenprod id=1 text="this product"]` creates `<a href="https://example.com/index.php?main_page=product_info&amp;products_id=1">this product</a>`.
- `[zenprod id=1 href_only=true]` creates `https://example.com/index.php?main_page=product_info&amp;products_id=1`.
- `[zenprod id=1 use_image=true]` creates `<a href="https://example.com/index.php?main_page=product_info&amp;products_id=1"><img src="images/matrox/mg200mms.gif" title="Matrox G200 MMS" alt="(image for) Matrox G200 MMS" width="100" height="80"></a>`.

### `zencat`:  Create a link for a category
Usage:
```
[zencat id=xx {text="link text"} {href_only=false|true}]
```
where
- `id=xx` is **required**.  The `xx` value identifies the ID of the associated category.
- `text="link text"` is _optional_.  If supplied, the `link text` replaces the category's name in the generated anchor link. It's ignored if `href_only=true` is included!
- `href_only=false|true` is _optional_.  If not supplied or set to `false`, the shortcode generates a full anchor link; otherwise, the shortcode generates _only_ the link.

Using the Zen Cart demo products as an example:

- `[zencat id=4]` creates `<a href="https://example.com/index.php?main_page=index&amp;cPath=1_4">Graphics Cards</a>`.
- `[zencat id=4 text="this category"]` creates `<a href="https://example.com/index.php?main_page=index&amp;cPath=1_4">this category</a>`.
- `[zencat id=4 href_only=true]` creates `https://example.com/index.php?main_page=index&amp;cPath=1_4`.
