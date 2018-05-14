To load properly module images, you need to use Raspiot angular directive called `moduleImage` that injects automatically your module full path to your relative image path.

## Example ##
You have module directory structure like this
```
<module root>
 ├─ res
   ├─ mybeautifulpicture.png
   ├─ logo.png
 ├─ desc.json
 ├─ mymodule.directive.html
 ├─ mymodule.directive.js
 ├─ mymodule.service.js
```

And you want to display `mybeautifulpicture.png` in mymodule configuration page
```
<div ...>
  <img src="res/mybeautifulpicture.png">
</div>
```
Then simply replace element attribute `src` by `mod-img-src` and the image path will be converted to real image path.

Your code will looks like this:
```
<div ...>
  <img mod-img-src="res/mybeautifulpicture.png">
</div>
```