Hugo fuse-search can be installed into any Hugo theme or directly into the project. No other tools but Hugo itself are required to make it work.

1. First, download or clone this repository (e.g. `git clone https://github.com/Theys96/hugo-fuse-search`). 
2. Merge the `assets` and `layouts` folder from this repository into your active Hugo theme or project. Merging folders can be done on Mac with e.g. `ditto hugo-fuse-search/layouts <your-theme>/layouts` and on Linux with `rsync -a hugo-fuse-search/layouts <your-theme>/layouts`.
3. Add the necessary components in your templates:
   
   - In the `<head>`:
     
     ```
     {{ partial "fuse-search/head.html" . }}
     ```
   - At the end but within the `<body>`:
     
     ```
     {{- partial "fuse-search/footer.html" . -}}
     ```

4. Activate search in your `config.toml` or `config.yaml` (example in toml):
  
   ``` 
   [outputs]
   home = ["HTML", "RSS", "JSON"]
   
   [params.search]
   enabled = true
   keyboardControlled = "topSearchbar"
   
   [params.search.topSearchbar]
   enabled = true
   ```
   
   This enabled search and the "top-searchbar", which is the search component that should look something like this:
   
   ![Anatole preview](https://raw.githubusercontent.com/theys96/hugo-fuse-search/master/meta/anatole.gif)