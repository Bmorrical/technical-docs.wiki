If you would like to host EZ Photo Store in your own domain, it's simple!  You can use this template to get started. 

Notice there is an **iFrame** and **Script** section which need to be included into your template.  Try this blank example on your server:

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>
    <title>Photo Preview - Login</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0">
</head>
<body>
<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
    
    <!-- This loads the EZ Photo Store iFrame-->
    <iframe id="ezPhotoStore-frame"
        width="100%" height="100%"
        src="https://cdn.ezphoto.store"
        allowfullscreen=""
        style="position:absolute; top:0; left: 0; border: 0;"
    >
    </iframe>
    
    <script>
        // This ensures iFrame height is correctly adjusted on load, resize, etc…
        window.addEventListener('message', function (e) {
            var this_frame = document.getElementById('ezPhotoStore-frame')
            if (this_frame.contentWindow === e.source) {
                this_frame.height = e.data.height + 'px'
                this_frame.style.height = e.data.height + 'px'
            }
        })
    </script>
    
</div>
</body>
</html>
```
