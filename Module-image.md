To load properly module images, you need to use Raspiot angular directive called `image module` that injects automatically your module full path to your relative image path.

## Example ##
You have module directory structure like this
```
```

And you want to display `mybeautifulpicture.png` in your module configuration page
```
<div ...>
  <img src="res/mybeautifulpicture.png">
</div>
```
Then simply replace element attribute `src` by `mod-img-src` and the image path will be converted to real image path.