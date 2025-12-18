Shop Metafields (Online Single Line Text for List)

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/ip-banned-shop-metafields.png" height="300" />

layout/theme.liquid (Added above head)
```
    {% assign ip_info_api = shop.metafields.custom.ip_info_api %}
    {% assign ip_banned_list = shop.metafields.custom.ip_banned_list %}
    {% assign ip_banned_country_list = shop.metafields.custom.ip_banned_country_list %}
    {% assign redirect_link = shop.metafields.custom.redirect_link %}
    {% assign ip_list = ip_banned_list | split: ", " %}
    {% assign ip_country_list = ip_banned_country_list | split: ", " %}
```
```
    <script>
        let ip_info_api = "{{ ip_info_api }}"
        let ip_banned_list = {{ ip_list | strip_newlines }}
        let ip_banned_country_list = {{ ip_country_list | strip_newlines }}
        let redirect_link = "{{ redirect_link }}"
        console.log('API:', ip_info_api);
        console.log('BannedList:', ip_banned_list);
        console.log('BannedCountry:', ip_banned_country_list);
        fetch(ip_info_api)
        .then(response => response.json())
        .then(data => {
            console.log(data);
            if((ip_banned_country_list).includes(data.country_code)){
                if(confirm("Sorry you are not allowed to enter this website!")){
                    window.location.href = redirect_link;
                } else {
                    window.location.href = redirect_link;
                }
            }
            if((ip_banned_list).includes(data.ip)){
                if(confirm("Sorry you are not allowed to enter this website!")){
                    window.location.href = redirect_link;
                } else {
                    window.location.href = redirect_link;
                }
            }
        })
        .catch(error => {
            console.error('Error fetching IP info:', error);
        });
    </script>
```
Alternative 
```
Cloudflare WAF (Web Application Firewall) - Paid
```