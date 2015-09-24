### JavaScript Snippet

```html
<!-- Start of Async br tracker Code -->
<!-- if JQuery is present please comment jquery code.-->
<script type="text/javascript">
    var brClient = "babyoye";
    (function() {

        <!-- Jquery Code Starts -->
        var brJq = document.createElement('script'); brJq.type = 'text/javascript'; brJq.async = false;
        brJq.src = 'https://code.jquery.com/jquery-2.1.4.min.js';
        (document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(brJq);
        <!-- Jquery Code Ends -->

        var brJs = document.createElement('script'); brJs.type = 'text/javascript'; brJs.async = false;
        brJs.src = '//d18twuc9uisynt.cloudfront.net/js/brEmbed.js';
        (document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(brJs);
    })();
</script>

<!-- End of Async br tracker Code -->
```

### HTML Metadata

```html
<div brProduct="<product id>" style="height:0px;"></div>
<div brUser="<user id>" style="height:0px;"/></div>
<div brAction="<cart / view / order / wish>" style="height:0px;"/></div> <!--cart, view, order, wishlist -->
```