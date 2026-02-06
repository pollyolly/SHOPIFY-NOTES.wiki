## Shopify Notes
### Shopify
```
Public Distribution - You need to pay $19 dollars one time payment store. This will make the app publicly available.
Custom Distribution - Register a Shopify store and can shared to the same one organization.
Orders and Payments - You can only accept orders and payments on a paid plan.
```
### render 'filename' (without .liquid)
```
Use to call files inside the snippet/ folder.

Example: shopify_theme/snippet/icon-bar.liquid

{% render 'icon-bar' %}
```
### We cannot use @theme with section blocks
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
main-product.liquid is using section block
```
{%- for block in section.blocks -%}
   {%- case block.type -%}
       {%- when '@app' -%}
          % render block %}
```
### For loop with index in Liquid
```
<div class="flex" id="product-swatch">
        {% assign prod_title = product.metafields.custom.product_title %}
        {% assign prod_links = product.metafields.custom.product_links %}
        {% assign prod_images = product.metafields.custom.product_images %}
        {% assign prod_shape = product.metafields.custom.product_shape %}
        {% assign links = prod_links | split: "," %}
        {% assign images = prod_images | split: "," %}
        <p>{{ prod_title }}</p>
        {% for item in links -%} 
            <a href="{{ shop.url | append :item | strip_newlines }}" class="product-link">
                {% if prod_shape == "circle" %}
                <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" data-val="{{ shop.url | append:item | strip_newlines }}" height="60" width="60" style="border-radius:50%;border:1px solid #ccc;" />
                {% endif %}
                {% if prod_shape == "square" %}
                    <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" data-val="{{ shop.url | append:item | strip_newlines }}" height="60" width="60" style="border:1px solid #ccc;"/>

                {% endif %}
            </a>
        {%- endfor %}
</div>
```
### To change the current theme from command line
```
$cd shopify_theme_dev
$shopify theme publish 

Then choose the theme to make it Live Online.
```

### Resource Link
[Shopify Liquid](https://shopify.github.io/liquid/tags/iteration/)