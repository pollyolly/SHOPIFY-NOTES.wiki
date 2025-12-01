## Shopify Notes

render filename (without .liquid)
```
Use to call files inside the snippet/ folder.

Example: shopify_theme/snippet/icon-bar.liquid

{% render 'icon-bar' %}
```
We cannot use @theme with section blocks
```
@theme is used for files in blocks/ folder to be called in {% content_for "blocks" %}

Example in shopify_theme/section/main-product.liquid is using section block so 
        we cannot add @theme and content_for "blocks" to generate the codes inside the blocks/ folder.

{% schema %}
{
  "name": "t:sections.main-product.name",
  "tag": "section",
  "class": "section",
  "blocks": [
    { "type": "@theme" }, //This will not work
    {    
      "type": "@app"
    },  
```