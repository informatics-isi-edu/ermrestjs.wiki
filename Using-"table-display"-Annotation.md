For information on the annotation **tag:isrd.isi.edu,2016:table-display** specifics you can refer this [document](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-table-display)

The annotation accepts 2 parameters: 

   1. pre_format
   2. markdown_pattern

The `markdown_pattern` parameter of the annotation accepts a markdown string which can contain templated columns for replacing them with their formatted values. It uses [Mustache](https://github.com/janl/mustache.js) for templating and returns a markdown string.

## Mustache Templating

The **Mustache** template format can be understood [here](https://github.com/janl/mustache.js#templates). To replace a column with its value in the template simply enclose it in 2 opening and closing curly braces `{{COLUMN_NAME}}`. 

**NOTE:** By default Mustache escapes special characters. To disable escaping a particular column value, enclose it in 3 opening and closing curly braces `{{{COLUMN_NAME}}}`. 

To specifically encode values; for example query strings of a url, you can use the **encode** block section in this way.
```javascript
{{#encode}}{{COLUMN_NAME}}{{/encode}}
``` 
Whatever that is present in the opening and closing of the encode block will be URL encoded.

## Markdown Formatting

Once templating is done, the returned string is passed to the markdown renderer. The renderer uses the default markdown syntax with some more features.

### 1. To render a link

```sh
# Without attributes
[ChaiseLink](https://dev.isrd.isi.edu/chaise/search)
#OUTPUT: <p><a href="https://dev.isrd.isi.edu/chaise/search">ChaiseLink</a></p>

# With attributes target, id and class .link
[ChaiseLink](https://dev.isrd.isi.edu/chaise/search){target=_blank .link #chaiseLink}
# OUTPUT: <p><a href="https://dev.isrd.isi.edu/chaise/search" target="_blank" class="link" id="chaiseLink">ChaiseLink</a></p>
```

### 2. To render a download link

```sh
# Download Link with classes .btn and .btn-primary
[Jquery Download](https://code.jquery.com/jquery-3.1.0.js){download .btn .btn-primary target=_blank}
# OUTPUT: <p><a href="https://code.jquery.com/jquery-3.1.0.js" download="" class="btn btn-primary" target="_blank">Jquery Download</a></p>
```
**NOTE:** please stick to the above format only to generate a download link.

### 3. To render Image

```sh
# Without any size attributes
![Image](http://assets.barcroftmedia.com.s3-website-eu-west-1.amazonaws.com/assets/images/recent-images-11.jpg)
# OUTPUT: <p><img src="http://assets.barcroftmedia.com.s3-website-eu-west-1.amazonaws.com/assets/images/recent-images-11.jpg" alt="Image"></p>

# Image with size attributes: width and height
![ImageWithSize](http://assets.barcroftmedia.com.s3-website-eu-west-1.amazonaws.com/assets/images/recent-images-11.jpg){width=800 height=300}
#OUTPUT: <p><img src="http://assets.barcroftmedia.com.s3-website-eu-west-1.amazonaws.com/assets/images/recent-images-11.jpg" alt="ImageWithSize" width="800" height="300"></p>

```

### 4. To render an iframe 

```sh
# Without any attributes (eg: height, width, name, class, id etc)
::: iframe [CAPTION](https://dev.isrd.isi.edu/chaise/search) \n:::
# OUTPUT: <p><div class="caption">CAPTION</div><iframe src="https://dev.isrd.isi.edu/chaise/search" ></iframe></p>


# With attributes width, height and a class .iframe
::: iframe [CAPTION](https://dev.isrd.isi.edu/chaise/search){width=800 height=300 .iframe} \n:::
# OUTPUT: <p><div class="caption">CAPTION</div><iframe src="https://dev.isrd.isi.edu/chaise/search" width="800" height="300" class="iframe" ></iframe></p>
```
If you provide an invalid link then instead of an iframe you will just get the internal markdown rendered
```sh
:::iframe *Invalid [CAPTION](https://dev.isrd.isi.edu/chaise/search) \n:::
# OUTPUT: <p><em>Invalid</em> <a href="https://dev.isrd.isi.edu/chaise/search">CAPTION</a></p>
```

