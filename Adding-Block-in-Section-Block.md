### Product Metafields
Product metafields

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-1_metafields.png" height="300"/>

Product images

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-2_images.png" height="300"/>

Product metafields definition

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-3_metafields_definition.png" height="300"/>

Product metafields title

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-4_metafields_title.png" height="300"/>

### Render Block in Product

/templates/product.json
```
{
  "sections": {
    "main": {
      "type": "main-product",
      "blocks": {
        "custom-product-swatch":{
            "type": "custom-product-swatch" 
        }   
      },  
      "block_order": [
        "vendor",
        "title",
        "price",
        "variant_picker",
        "quantity_selector",
        "buy_buttons",
        "description",
        "share",
        "custom-product-swatch"
      ], 
```
/assets/global.js
```
const current_prod = window.location.href;
document.querySelectorAll(`#product-swatch a > img`).forEach(elem =>{
    if(elem.getAttribute('data-val') == current_prod){
        elem.classList.add("product-swatch-active");
    }    
});
```
/assets/base.css
```
.product-swatch-active {
  border: 1px solid #000 !important;
}
.product-link {
  text-decoration:none !important;
  margin-right:10px;
}
```
/snippets/custom_product_swatch.liquid 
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
                   <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" 
                       style="border-radius:50%;border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item | strip_newlines }}" />
                {% endif %}
                {% if prod_shape == "square" %}
                    <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" 
                       style="border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item | strip_newlines }}" />

                {% endif %}
            </a>
        {%- endfor %}
</div>
```
/sections/main-product.liquid
```
          {%- for block in section.blocks -%}
            {%- case block.type -%}
              {%- when 'custom-product-swatch' -%}
                {% render 'custom_product_swatch' %} //This is custom_product_swatch.liquid (without .liquid)
              {%- when '@app' -%}
                {% render block %}
```
```
{% schema %}
{
  "name": "t:sections.main-product.name",
  "tag": "section",
  "class": "section",
  "blocks": [
   {
        "type": "custom-product-swatch",
        "name": "Custom Product Swatch",
        "settings": [
            {    
            "type": "text",
            "id": "custom-product-swatch",
            "label": "Custom Product Swatch"
            }    
        ]    
    },
```
Resource Link

[Adding Custom Block in Section Block](https://www.youtube.com/watch?v=ODSDFZs46PU&t=196s)