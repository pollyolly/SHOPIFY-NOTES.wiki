### Custom Block inside Custom Section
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
/sections/custom_section.liquid
```
{% schema %}
{
    "name": "Section",
    "settings": [
    
    ],  
    "blocks":[
        {   
            "type": "@theme" //We need this to load the Blocks inside block/ folder
        },  
        {   
            "type": "@app"
        }   
    ],  
    "presets":[
        {   
            "name": "Custom Section",
        }   
    ]   
}
{% endschema %}
<div>
        {% content_for "blocks" %} //We need this to render the blocks inside block/ folder
</div>
```
/blocks/custom_block.liquid
```
{% schema %}
{
    "name": "product_swatch",
    "settings":[
        {   
            "type": "product",
            "label": "Product Swatch",
            "id": "product_swatch"
        }   
    ],  
    "presets":[
        {   
            "name": "Product Swatch"
        }   
    ]   
}
{% endschema %}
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