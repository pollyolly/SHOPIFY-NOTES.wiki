### Theme Settings: Product information
Product Page - Settings

[Sample Settings](https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-page-settings.png)
```
Product information:
   Width: Medium
  Layout: Thumbnail
```
Banner - Prevent image to resize
```
Height: Adapt to first image
```
### App
Judge Me - Settings
```
Cards Carousel:
  Reviews selection: Custom products
    Select products: Choose products
        Star Rating: 3 - 5 star only
  No image fallback: Product image
       Image ration: 4:3
Average rating text: disabled
```
Search and Discovery (Related Products)
```
Recommendation: Add Recommendation
```
### Fulfillment
Products - Settings (Product not showing on collection)
```
Products: 
  In Shopify check Product -> Publishing: Online Store, Point of Sale, Inbox
```
Price - Settings (Compare Price not showing)
```
  In AutoDS check Products -> Edit -> Variants -> Edit -> Compare Price: Set Percentage (i.e. 80)
```
### Custom Liquid Block
Payment Icons
```
<div class="payment-icons-wrapper">
  <p style="font-size: 14px; color: #555;">Secure payments with:</p>
  <ul style="display: flex; gap: 10px; list-style: none; padding: 0; margin: 0;">
    {%- for type in shop.enabled_payment_types -%}
      <li>
        {{ type | payment_type_svg_tag: class: 'icon icon--full-color' }}
      </li>
    {%- endfor -%}
  </ul>
</div>
```
Stock Quantity
```
Add in Product Information -> Block-> Inventory Status
```
Display Shipping Fee on Product page
```
{% assign prod_price = product.price_max | money_without_currency | plus: 0 %}
{% if prod_price >= 300.00 %}
Free Shipping on total purchase above 300 SAR
{% else %}
Shipping Fee is 25 SAR
{% endif %}
```
Display (9 People are viewing this right now) - Not Recommended for PDP
```
"now" | date: "%N" -> "now" current date convert into 9 digit number sample 928616331
"now" | date: "%N" | modulo: 100 -> divide 928616331 / 100 = 9286163.31 then get remainder 31
"now" | date: "%N" | modulo: 100 | plus: 1 -> plus 1. 1 + 31 = 31
```
```
{%- assign random_number = "now" | date: "%N" | modulo: 100 | plus: 1 -%} 
<div><span><svg style="animation: blinking_effect 1s infinite;vertical-align:middle;" width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
 <path d="M2.42012 12.7132C2.28394 12.4975 2.21584 12.3897 2.17772 12.2234C2.14909 12.0985 2.14909 11.9015 2.17772 11.7766C2.21584 11.6103 2.28394 11.5025 2.42012 11.2868C3.54553 9.50484 6.8954 5 12.0004 5C17.1054 5 20.4553 9.50484 21.5807 11.2868C21.7169 11.5025 21.785 11.6103 21.8231 11.7766C21.8517 11.9015 21.8517 12.0985 21.8231 12.2234C21.785 12.3897 21.7169 12.4975 21.5807 12.7132C20.4553 14.4952 17.1054 19 12.0004 19C6.8954 19 3.54553 14.4952 2.42012 12.7132Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
 <path d="M12.0004 15C13.6573 15 15.0004 13.6569 15.0004 12C15.0004 10.3431 13.6573 9 12.0004 9C10.3435 9 9.0004 10.3431 9.0004 12C9.0004 13.6569 10.3435 15 12.0004 15Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
 </svg> {{ random_number }} People are viewing this right now </span></div>
```
Display (Sold last hour) - Not Recommended for PDP
```
{% assign unique_seed = product.id | append: 'now' | date: '%N' %}
{% assign sold_count = unique_seed | modulo: 10 | plus: 1 %}
{% assign last_hour = unique_seed | modulo: 15 | plus: 1 %}
<div><span><svg style="animation: blinking_effect 1s infinite;vertical-align:middle;" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" width="30px" height="30px" viewBox="0 0 256 256" xml:space="preserve">
<g style="stroke: none; stroke-width: 0; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: none; fill-rule: nonzero; opacity: 1;" transform="translate(1.4065934065934016 1.4065934065934016) scale(2.81 2.81)">
	<path d="M 56.122 59.147 H 7.072 C 3.173 59.147 0 55.975 0 52.075 V 25.059 c 0 -3.9 3.173 -7.072 7.072 -7.072 h 59.785 c 3.899 0 7.072 3.172 7.072 7.072 v 17.9 c 0 0.552 -0.447 1 -1 1 s -1 -0.448 -1 -1 v -17.9 c 0 -2.797 -2.275 -5.072 -5.072 -5.072 H 7.072 C 4.275 19.987 2 22.262 2 25.059 v 27.016 c 0 2.798 2.275 5.073 5.072 5.073 h 49.05 c 0.553 0 1 0.447 1 1 S 56.675 59.147 56.122 59.147 z" style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: rgb(0,0,0); fill-rule: nonzero; opacity: 1;" transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round"/>
	<path d="M 86.281 51.46 l -4.797 -4.623 c -0.703 -0.679 -1.67 -1.064 -2.604 -1.039 c -0.885 0.017 -1.699 0.366 -2.293 0.982 c -0.367 0.381 -0.613 0.842 -0.756 1.342 c -0.518 -0.293 -1.092 -0.47 -1.689 -0.484 c -0.935 -0.024 -1.811 0.325 -2.442 0.981 c -0.542 0.562 -0.836 1.293 -0.877 2.082 c -0.114 -0.014 -0.226 -0.038 -0.341 -0.041 c -0.937 -0.026 -1.809 0.327 -2.441 0.981 c -0.331 0.343 -0.57 0.75 -0.72 1.194 L 64.15 49.78 c -0.672 -0.648 -1.544 -1.018 -2.455 -1.039 c -0.968 -0.032 -1.81 0.326 -2.442 0.981 c -0.632 0.655 -0.948 1.535 -0.892 2.477 c 0.056 0.909 0.456 1.766 1.128 2.415 l 10.579 10.197 l -2.081 0.32 c -0.904 0.139 -1.68 0.628 -2.183 1.376 c -0.512 0.76 -0.681 1.724 -0.463 2.644 c 0.393 1.665 1.94 2.861 3.588 2.861 c 0.17 0 0.342 -0.013 0.513 -0.039 l 11.915 -1.834 c 2.263 -0.34 4.274 -1.365 5.818 -2.966 C 91.267 62.927 90.866 55.878 86.281 51.46 z M 85.735 65.786 c -1.235 1.281 -2.852 2.102 -4.679 2.377 l -11.919 1.835 c -0.798 0.121 -1.652 -0.473 -1.849 -1.306 c -0.092 -0.386 -0.03 -0.765 0.174 -1.066 c 0.188 -0.28 0.483 -0.464 0.83 -0.518 l 4.077 -0.627 c 0.375 -0.058 0.686 -0.323 0.801 -0.686 s 0.015 -0.759 -0.259 -1.022 L 60.878 53.175 c -0.311 -0.3 -0.495 -0.689 -0.52 -1.098 c -0.022 -0.376 0.097 -0.72 0.335 -0.968 c 0.239 -0.247 0.547 -0.371 0.955 -0.37 c 0.408 0.01 0.805 0.181 1.115 0.479 l 5.515 5.315 l 3.226 3.11 c 0.194 0.187 0.444 0.28 0.694 0.28 c 0.262 0 0.523 -0.103 0.72 -0.306 c 0.384 -0.397 0.372 -1.031 -0.025 -1.414 l -3.224 -3.107 c -0.001 -0.001 -0.001 -0.002 -0.002 -0.003 l -0.006 -0.006 c -0.307 -0.299 -0.49 -0.686 -0.514 -1.092 c -0.022 -0.376 0.096 -0.72 0.335 -0.968 c 0.239 -0.247 0.548 -0.405 0.955 -0.369 c 0.408 0.01 0.805 0.18 1.114 0.478 l 3.226 3.109 c 0.098 0.095 0.211 0.165 0.331 0.211 c 0.05 0.02 0.103 0.018 0.155 0.029 c 0.07 0.015 0.138 0.04 0.208 0.04 c 0.003 0 0.005 -0.002 0.008 -0.002 c 0.098 -0.001 0.193 -0.028 0.287 -0.057 c 0.031 -0.009 0.063 -0.007 0.093 -0.02 c 0.122 -0.051 0.235 -0.126 0.332 -0.227 c 0.384 -0.398 0.372 -1.031 -0.025 -1.414 l -2.842 -2.739 c -0.309 -0.299 -0.493 -0.688 -0.518 -1.096 c -0.022 -0.376 0.096 -0.72 0.336 -0.968 c 0.238 -0.247 0.609 -0.368 0.953 -0.37 c 0.409 0.01 0.806 0.181 1.116 0.479 l 2.785 2.684 c 0.398 0.385 1.03 0.372 1.414 -0.025 c 0.384 -0.398 0.372 -1.031 -0.025 -1.414 l -1.173 -1.13 c -0.31 -0.3 -0.494 -0.689 -0.518 -1.096 c -0.022 -0.376 0.096 -0.72 0.336 -0.968 c 0.224 -0.232 0.539 -0.363 0.89 -0.37 c 0.422 0.006 0.853 0.167 1.179 0.479 l 4.797 4.623 C 88.684 56.553 89.061 62.334 85.735 65.786 z" style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: rgb(0,0,0); fill-rule: nonzero; opacity: 1;" transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round"/>
	<path d="M 27.222 35.406 V 33.55 c 0 -2.294 -1.867 -4.16 -4.16 -4.16 h -6.406 c -0.552 0 -1 0.448 -1 1 v 8.178 v 8.178 c 0 0.553 0.448 1 1 1 h 6.406 c 2.294 0 4.16 -1.867 4.16 -4.16 v -1.857 c 0 -1.271 -0.585 -2.397 -1.487 -3.161 C 26.637 37.803 27.222 36.677 27.222 35.406 z M 25.222 41.728 v 1.857 c 0 1.191 -0.969 2.16 -2.16 2.16 h -5.406 v -6.178 h 5.406 C 24.253 39.567 25.222 40.536 25.222 41.728 z M 17.656 37.567 v -6.178 h 5.406 c 1.191 0 2.16 0.969 2.16 2.16 v 1.857 c 0 1.191 -0.969 2.16 -2.16 2.16 H 17.656 z" style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: rgb(0,0,0); fill-rule: nonzero; opacity: 1;" transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round"/>
	<path d="M 37.37 47.745 c -3.189 0 -5.783 -2.399 -5.783 -5.347 V 30.389 c 0 -0.552 0.448 -1 1 -1 c 0.552 0 1 0.448 1 1 v 12.008 c 0 1.846 1.697 3.347 3.783 3.347 s 3.783 -1.502 3.783 -3.347 V 30.389 c 0 -0.552 0.448 -1 1 -1 c 0.552 0 1 0.448 1 1 v 12.008 C 43.154 45.346 40.559 47.745 37.37 47.745 z" style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: rgb(0,0,0); fill-rule: nonzero; opacity: 1;" transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round"/>
	<path d="M 57.803 29.541 c -0.468 -0.294 -1.084 -0.149 -1.378 0.318 l -3.935 6.302 l -3.935 -6.302 c -0.294 -0.468 -0.911 -0.612 -1.378 -0.318 c -0.469 0.292 -0.611 0.909 -0.319 1.378 l 4.632 7.418 v 8.408 c 0 0.553 0.447 1 1 1 s 1 -0.447 1 -1 v -8.407 l 4.632 -7.419 C 58.414 30.45 58.271 29.834 57.803 29.541 z" style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: rgb(0,0,0); fill-rule: nonzero; opacity: 1;" transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round"/>
</g>
</svg> {{ sold_count }} sold in last {{last_hour}} hours</span></div>
```
```
/* assets/base.css */
@keyframes blinking_effect {
  0% { 
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
```
Display (Easy Return - 1 Year warranty)
```
<div style="text-align:center;color:red;border:1px solid #d6d6d3;border-radius:5px;margin-top:-20px;margin-bottom:-10px;">
<p>Easy Return - 1 Year warranty</p>
</div>
```
Display Custom Heading (h2) in Homepage
```
Richtext Editor:
    Heading: Small
```
```
/* Heading Design */
h2.rich-text__heading {
  color:#008000 !important;
}
@media (min-width: 1100px) {
h2.rich-text__heading::before {
    display: inline-block;
    content: " ";
    height: 0;
    border-top: 1px solid transparent;
    border-bottom: 1px solid transparent;
    border-right: 20rem solid #347928;
    justify-self: stretch;
    vertical-align: middle;
}
h2.rich-text__heading::after {
    display: inline-block;
    content: " ";
    height: 0;
    border-top: 1px solid transparent;
    border-bottom: 1px solid transparent;
    border-left: 20rem solid #347928;
    justify-self: stretch;
    vertical-align: middle;
}
}
```
### Tracking Order 
```
<form method="get" action="#" id="TrackingForm" accept-charset="UTF-8" class="tracking-number-form">
  <label for="tracking-number" class="tracking-number-label">Tracking number:</label>
  <input type="text" required id="tracking-number" name="number" value="" placeholder="e.g. RC123456789UA" class="tracking-number-input">
  <input type="button" class="tracking-number-button" value="Track my order" onclick="productTracking">
</form>
```
js
```
/* Tracking Number */
function productTracking(){
    var tracking_number = document.getElementById('tracking-number').value.trim();
    if (tracking_number.length < 5) { 
        alert('Invalid tracking number. Please check your Tracking Number.');
    } else {
        window.open('https://t.17track.net/en#nums=' + tracking_number);
    }    
}
```
### Clickable Dropdown Menu
```
Using onclick=""
```
snippets/header-dropdown-menu.liquid
```liquid
{% comment %}
  Renders a standard dropdown style menu for the header.

  Usage:
  {% render 'header-dropdown-menu' %}
{% endcomment %}

<nav class="header__inline-menu">
  <ul class="list-menu list-menu--inline" role="list">
    {%- for link in section.settings.menu.links -%}
      <li>
        {%- if link.links != blank -%}
          <header-menu>
            <details id="Details-HeaderMenu-{{ forloop.index }}">
              <summary
                id="HeaderMenu-{{ link.handle }}"
                class="header__menu-item list-menu__item link focus-inset"
              >
			  	<span onclick="openWindow('{{ link.url }}')"
                  {%- if link.child_active %}
                    class="header__active-menu-item"
                  {% endif %}
                >
				{{- link.title | escape -}}
				</span>
				<!-- a href="{{ link.url }}"
                  {%- if link.child_active %}
                    class="header__active-menu-item"
                  {% endif %}
                >
				{{- link.title | escape -}}
                </a -->

                {{- 'icon-caret.svg' | inline_asset_content -}}
              </summary>
              <ul
                id="HeaderMenu-MenuList-{{ forloop.index }}"
                class="header__submenu list-menu list-menu--disclosure color-{{ section.settings.menu_color_scheme }} gradient caption-large motion-reduce global-settings-popup"
                role="list"
                tabindex="-1"
              >
                {%- for childlink in link.links -%}
                  <li>
                    {%- if childlink.links == blank -%}
                      <a
                        id="HeaderMenu-{{ link.handle }}-{{ childlink.handle }}"
                        href="{{ childlink.url }}"
                        class="header__menu-item list-menu__item link link--text focus-inset caption-large{% if childlink.current %} list-menu__item--active{% endif %}"
                        {% if childlink.current %}
                          aria-current="page"
                        {% endif %}
                      >
                        {{ childlink.title | escape }}
                      </a>
                    {%- else -%}
                      <details id="Details-HeaderSubMenu-{{ link.handle }}-{{ childlink.handle }}">
                        <summary
                          id="HeaderMenu-{{ link.handle }}-{{ childlink.handle }}"
                          class="header__menu-item link link--text list-menu__item focus-inset caption-large"
                        >
						  <span onclick="openWindow('{{ childlink.url }}')">{{ childlink.title | escape }}</span>
					      <!-- a href="{{ childlink.url}}">{{ childlink.title }}</a -->
                          {{- 'icon-caret.svg' | inline_asset_content -}}
                        </summary>
```
### Clickable Drawer Menu
```
Using onclick=""
```
snippets/header-drawer.liquid
```liquid
{% comment %}
  Renders a header drawer menu for mobile and desktop.

  Usage:
  {% render 'header-drawer' %}
{% endcomment %}

<header-drawer data-breakpoint="{% if section.settings.menu_type_desktop == 'drawer' %}desktop{% else %}tablet{% endif %}">
  <details id="Details-menu-drawer-container" class="menu-drawer-container">
    <summary
      class="header__icon header__icon--menu header__icon--summary link focus-inset"
      aria-label="{{ 'sections.header.menu' | t }}"
    >
      <span>
        {{- 'icon-hamburger.svg' | inline_asset_content -}}
        {{- 'icon-close.svg' | inline_asset_content -}}
      </span>
    </summary>
    <div id="menu-drawer" class="gradient menu-drawer motion-reduce color-{{ section.settings.menu_color_scheme }}">
      <div class="menu-drawer__inner-container">
        <div class="menu-drawer__navigation-container">
          <nav class="menu-drawer__navigation">
            <ul class="menu-drawer__menu has-submenu list-menu" role="list">
              {%- for link in section.settings.menu.links -%}
                <li>
                  {%- if link.links != blank -%}
                    <details id="Details-menu-drawer-menu-item-{{ forloop.index }}">
					<summary
                        id="HeaderDrawer-{{ link.handle }}"
                        class="menu-drawer__menu-item list-menu__item link link--text focus-inset{% if link.child_active %} menu-drawer__menu-item--active{% endif %}"
                      >
					    <span onclick="openWindow('{{ link.url }}')">{{ link.title | escape }}</span>
                        <span class="svg-wrapper">
                          {{- 'icon-arrow.svg' | inline_asset_content -}}
                        </span>
                        <span class="svg-wrapper">
                          {{- 'icon-caret.svg' | inline_asset_content -}}
                        </span>
                      </summary>
                      <div
                        id="link-{{ link.handle | escape }}"
                        class="menu-drawer__submenu has-submenu gradient motion-reduce"
                        tabindex="-1"
                      >
                        <div class="menu-drawer__inner-submenu">
                          <button class="menu-drawer__close-button link link--text focus-inset" aria-expanded="true">
                            <span class="svg-wrapper">
                              {{- 'icon-arrow.svg' | inline_asset_content -}}
                            </span>
                            {{ link.title | escape }}
                          </button>
                          <ul class="menu-drawer__menu list-menu" role="list" tabindex="-1">
                            {%- for childlink in link.links -%}
                              <li>
                                {%- if childlink.links == blank -%}
                                  <a
                                    id="HeaderDrawer-{{ link.handle }}-{{ childlink.handle }}"
                                    href="{{ childlink.url }}"
                                    class="menu-drawer__menu-item link link--text list-menu__item focus-inset{% if childlink.current %} menu-drawer__menu-item--active{% endif %}"
                                    {% if childlink.current %}
                                      aria-current="page"
                                    {% endif %}
                                  >
                                    {{ childlink.title | escape }}
                                  </a>
                                {%- else -%}
                                  <details id="Details-menu-drawer-{{ link.handle }}-{{ childlink.handle }}">
                                    <summary
                                      id="HeaderDrawer-{{ link.handle }}-{{ childlink.handle }}"
                                      class="menu-drawer__menu-item link link--text list-menu__item focus-inset"
                                    >
									<!--{{ childlink.title | escape }} -->
									  <span onclick="openWindow('{{ childlink.url }}')">{{ childlink.title | escape }}</span>
									  <span class="svg-wrapper">
                                        {{- 'icon-arrow.svg' | inline_asset_content -}}
                                      </span>
                                      <span class="svg-wrapper">
                                        {{- 'icon-caret.svg' | inline_asset_content -}}
                                      </span>
                                    </summary>
```
#### Js and Css
assets/global.js
```js
function openWindow(url){ //Open Link using onclick="openWindow('')"
   window.location.href = url;
}
```
assets/base.css
```css
/* Theme Color, Button and Navigation */
.site-nav__link:hover {
   color:#1AA100 !important;
}
.header {
  max-width:1600px !important;
}
.header__menu-item:hover {
   color: #1AA100 !important;
}
.header__inline-menu {
  letter-spacing: 0rem;
}
button:hover, .button:hover {
   background-color: #1AA100 !important;
   color: #FFFFFF !important;
}
.card__heading > a:hover {
  color: #1AA100 !important;
}
.footer-block__details-content {
  font-size:1.4rem;
}
.collection__view-all > .button:hover {
    background-color: #000 !important;
}
.collection__view-all > .button {
    background-color: #1aa100;
}
/* Remove Big Check when Loading */
.cart-notification__heading .icon-checkmark { display: none; }
.cart-notification.active .icon.icon-checkmark { display: block; }
/* Tracking Number */
.tracking-number-form {
  display:flex;
  flex-direction: column;
}
.tracking-number-label {
   font-size:1.5rem;
}
.tracking-number-input {
   padding:1.5rem;
   font-size:1.5rem;
}
.tracking-number-button:hover {
   background-color:#181818;
   color:#fff;
}
.tracking-number-button {
  letter-spacing: .07rem;
  font-size:1em;
  font-weight:500;
  margin-top:20px;
  padding: 10px;
  background-color:#1aa100;
  border:1px solid #000;
}
/* Heading Design*/
h2.rich-text__heading {
  color:#008000 !important;
}
@media (min-width: 1100px) {
h2.rich-text__heading::before {
    display: inline-block;
    content: " ";
    height: 0;
    border-top: 1px solid transparent;
    border-bottom: 1px solid transparent;
    border-right: 20rem solid #347928;
    justify-self: stretch;
    vertical-align: middle;
}
h2.rich-text__heading::after {
    display: inline-block;
    content: " ";
    height: 0;
    border-top: 1px solid transparent;
    border-bottom: 1px solid transparent;
    border-left: 20rem solid #347928;
    justify-self: stretch;
    vertical-align: middle;
}   
}
/* Product Payment Button */
button.shopify-payment-button__button--unbranded {
  font-size: 0rem;
}
.shopify-payment-button__button--unbranded::before {
  content: "Order Now" !important;
  font-size: 1.6rem;
  position: static !important;
}
.shopify-payment-button__button {
  background-color: #1AA100 !important;
}
.shopify-payment-button__button:hover {
  background-color: #181818 !important;
}
.product-form__input--pill input[type=radio]:checked+label { /* Product Variant Button */
  background-color: #1AA100 !important;
}
#shopify-section-template--25390546190623__1770642656549241c2 { /* Join Our Newsletter */
  background-color: #f3f3f3;
}
.price__regular, .price-item--regular { /* Product Price */
  color: #1AA100 !important;
}
/* Product Sale Price */
.price__badge-sale, .price__badge-sold-out {
  background-color:#FF0000 !important;
}
.price-item--last {
  color:#008000 !important;
  font-weight: 600;
}
.badge--bottom-left {
  background-color:#FF0000 !important;
}
/* Product Inventory */
.product__inventory > .svg-wrapper {
  display:none !important;
}
/* Featured Product */
#ProductSubmitButton-template--25390546190623__featured_product_WdGq4D {
  display: none;
}
/* Animations */
@keyframes blinking_effect {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
/* End */
```
### Set Product Max Quantity to 3 (Product and Cart)
main-product.liquid
```liquid
<quantity-input class="quantity" data-url="{{ product.url }}" data-section="{{ section.id }}">
                      <button class="quantity__button" name="minus" type="button">
                        <span class="visually-hidden">
                          {{- 'products.product.quantity.decrease' | t: product: product.title | escape -}}
                        </span>
                        <span class="svg-wrapper">
                          {{- 'icon-minus.svg' | inline_asset_content -}}
                        </span>
                      </button>
                      <input
                        readonly
                        class="quantity__input"
                        type="number"
                        name="quantity"
                        id="Quantity-{{ section.id }}"
                        data-cart-quantity="{{ cart_qty }}"
                        data-min="{{ product.selected_or_first_available_variant.quantity_rule.min }}"
                        min="{{ product.selected_or_first_available_variant.quantity_rule.min }}"
                        {% comment %}{% if product.selected_or_first_available_variant.quantity_rule.max != null %}
                          data-max="{{ product.selected_or_first_available_variant.quantity_rule.max }}"
                          max="{{ product.selected_or_first_available_variant.quantity_rule.max }}"
                        {% endif %}
                        {% endcomment %}
                        data-max="3"
                        max="3"
                        step="{{ product.selected_or_first_available_variant.quantity_rule.increment }}"
                        value="{{ product.selected_or_first_available_variant.quantity_rule.min }}"
                        form="{{ product_form_id }}"
                      >
                      <button class="quantity__button" name="plus" type="button">
                        <span class="visually-hidden">
                          {{- 'products.product.quantity.increase' | t: product: product.title | escape -}}
                        </span>
                        <span class="svg-wrapper">
                          {{- 'icon-plus.svg' | inline_asset_content -}}
                        </span>
                      </button>
                    </quantity-input>
```
main-cart-items.liquid
```liquid
<quantity-input class="quantity cart-quantity">
                              {% assign can_update_quantity = item.instructions.can_update_quantity | default: true %}
                              <button
                                class="quantity__button"
                                name="minus"
                                type="button"
                                {% if can_update_quantity == false %}
                                  disabled
                                {% endif %}
                              >
                                <span class="visually-hidden">
                                  {{- 'products.product.quantity.decrease' | t: product: item.product.title | escape -}}
                                </span>
                                <span class="svg-wrapper">
                                  {{- 'icon-minus.svg' | inline_asset_content -}}
                                </span>
                              </button>
                              <input
                                readonly
                                class="quantity__input"
                                data-quantity-variant-id="{{ item.variant.id }}"
                                type="number"
                                name="updates[]"
                                value="{{ item.quantity }}"
                                {% # theme-check-disable %}
                                data-cart-quantity="{{ cart | item_count_for_variant: item.variant.id }}"
                                min="0"
                                data-min="{{ item.variant.quantity_rule.min }}"
                                {% comment %}{% if item.variant.quantity_rule.max != null %}
                                  max="{{ item.variant.quantity_rule.max }}"
                                {% endif %}
                                {% endcomment %}
                                data-max="3"
                                max="3"
                                step="{{ item.variant.quantity_rule.increment }}"
                                {% # theme-check-enable %}
                                aria-label="{{ 'products.product.quantity.input_label' | t: product: item.product.title | escape }}"
                                id="Quantity-{{ item.index | plus: 1 }}"
                                data-index="{{ item.index | plus: 1 }}"
                                {% if can_update_quantity == false %}
                                  disabled
                                {% endif %}
                              >
                              <button
                                class="quantity__button"
                                name="plus"
                                type="button"
                                {% if can_update_quantity == false %}
                                  disabled
                                {% endif %}
                              >
                                <span class="visually-hidden">
                                  {{- 'products.product.quantity.increase' | t: product: item.product.title | escape -}}
                                </span>
                                <span class="svg-wrapper">
                                  {{- 'icon-plus.svg' | inline_asset_content -}}
                                </span>
                              </button>
                            </quantity-input>
```