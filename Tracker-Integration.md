### JavaScript Snippet

```html
<!-- Start of br tracker Code -->

<script type="text/javascript">
    var brClient = "babyoye";
    (function() {
    
        <!-- if JQuery is present please comment jquery code. -->
        <!-- Jquery Code Starts -->
        var brJq = document.createElement('script'); 
        brJq.type = 'text/javascript'; brJq.async = false;
        brJq.src = 'https://code.jquery.com/jquery-2.1.4.min.js';
        (document.getElementsByTagName('head')[0] || 
        document.getElementsByTagName('body')[0]).appendChild(brJq);
        <!-- Jquery Code Ends -->

        var brJs = document.createElement('script'); 
        brJs.type = 'text/javascript'; brJs.async = false;
        brJs.src = '//d18twuc9uisynt.cloudfront.net/js/brEmbed.js';
        (document.getElementsByTagName('head')[0] ||
        document.getElementsByTagName('body')[0]).appendChild(brJs);
    })();
</script>

<!-- End of br tracker Code -->
```

### HTML Metadata

Attributes   
```json
brAction  : product view page / add to cart page / order success page  
brProduct : product view page / add to cart page / order success page   
            multiple products in cart / order: comma separated  
brUser    : all pages. when user is logged in  
```

```html
<div brProduct="<product id>" style="height:0px;"></div>
<div brUser="<user id>" style="height:0px;"/></div>
<div brAction="<cart / view / order>" style="height:0px;"/></div>
```