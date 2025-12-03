### Custom Block inside Custom Section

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
            <a href="{{ shop.url | append :item }}" style="text-decoration:none !important;margin-right:10px;">
                {% if prod_shape == "circle" %}
                <image src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] }}" 
                       style="border-radius:50%;border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item }}" />
                {% endif %}
                {% if prod_shape == "square" %}
                    <image src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] }}" 
                       style="border:1px solid #ccc;height:60px;width:60px;" data-val="{{ shop.url | append:item }}" />

                {% endif %}
            </a>
        {%- endfor %}
</div>
```