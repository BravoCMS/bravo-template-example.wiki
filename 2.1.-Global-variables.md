Global variables are initialized in all(pages, tags) templates

## `site` global website settings

`$site.logo` - `array` containing information about logo settings

`$site.logo.type` - `string` containing either "image" or "text" value, represents type of the logo

`$site.logo.text` - `string` containing text logotype value to display on page

site.logo.text_font string selected font name
site.logo.text_size string selected font size
site.logo.text_color string selected font color
site.logo.image string image url

site.languages array languages available on site
site.active_language array current active language

site.home_url string url to home page
site.url_part string language part for urls

site.currencies array currencies available on site
site.active_currency array currently active currency
