## Shopify Notes
### Shopify Distribution
```
Public Distribution - You need to pay $19 dollars one time payment store. This will make the app publicly available.
Custom Distribution - Register a Shopify store and can shared to the same one organization.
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
        {% assign prod_title = product.metafields.custom.product_title %} //"product title"
        {% assign prod_links = product.metafields.custom.product_links %} //"link-1, link-2, link-3"
        {% assign prod_images = product.metafields.custom.product_images %} //"image-1, image-2, image-3"
        {% assign prod_shape = product.metafields.custom.product_shape %} //"circle"
        {% assign links = prod_links | split: "," %}
        {% assign images = prod_images | split: "," %}
        <p>{{ prod_title }}</p>
        {% for item in links -%} 
            <a href="{{ shop.url | append :item | strip_newlines }}" style="text-decoration:none !important;margin-right:10px;">
                {% if prod_shape == "circle" %}
                <image src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" 
                       style="border-radius:50%;border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item | strip_newlines }}"/>
                {% endif %}
                {% if prod_shape == "square" %}
                    <image src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" 
                       style="border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item | strip_newlines }}"/>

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