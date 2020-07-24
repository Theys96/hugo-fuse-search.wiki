Before configuring Hugo fuse-search, install the files  and activate search in your `config.toml` or `config.yaml` (example in toml):\
(full explanation on the [[Installation|installation]] Wiki page)
  
``` 
[outputs]
home = ["HTML", "RSS", "JSON"]

[params.search]
enabled = true
keyboardControlled = "topSearchbar"

[params.search.topSearchbar]
enabled = true
```
	
The `outputs.home` setting is set to instruct Hugo to output a `index.json` file which is used by the search engine to index the website. The `search.enabled` parameter can be used to turn search on and off. This parameter can also be set in front matter to allow for search on a per-page basis. The `search.keyboardControlled` parameter configures that the top searchbar can be controlled with the keyboard (e.g. using the Cmd+/ command and the arrow keys).
	
## `config.yaml` Options

Currently, the full possible configuration looks like the the following (pseudo YAML).

```
params:
  search: 
    enabled: true / false
    keyboardControlled: topSearchbar / fullscreenSearchbar
    topSearchbar:
      enabled: true / false
      position: left / center / right
    fullscreenSearchbar:
      enabled: true / false
      theme: dark / light
```

* `search.keyboardControlled` configures which search component can be controlled with the keyboard. These keyboard controls include Cmd+/ for activating search and the arrow keys for navigating the results.
* `search.topSearchbar.position` positions the "top searchbar" (if enabled) either on the left or right side, or centered, at the top of the web page.centered. 
* `fullscreenSearchbar.theme` configures the "fullscreen searchbar" (if enabled) to use the light or dark theme that is included in the standard styling. Note that colors can be easily customized for more precise design of the color scheming.

## Color schemes

The file `assets/scss/_fuse-search-colors.scss` contains the SCSS variables for the colors in all of the search components. Here, the color scheme can be easily customized.

