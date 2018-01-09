How to caption images
---------------------
They should be cell outputs. The cell metadata should have,

```javascript
{
  "trusted": true,
  "label": "fig:somelabel",
  "caption": "A captioned SVG"
}
```

Then, make sure your config file has,

```python
import dissertate
c.Exporter.template_file = dissertate.markdown_template_path()
```


Notes
-----

As noted in the issue thread, @takluyver's 
[BookBook](https://github.com/takluyver/bookbook) does a merge/concat to 
implement a use case very similar to mine.  Briefly skimming his repository 
made me realize a few features to keep in mind. In particular, when 
translating to latex -- the typical case for academic dissertation writers 
-- it helps to preserve internal linking. (I didn't finish reading 
[the code](https://github.com/takluyver/bookbook/blob/master/bookbook/latex.py), 
but I think he does this by injecting latex labels by notebook.) 

BookBook also uses `<number>-<name>.ipynb` semantics for sorting. 
Specifically, it's a glob over `*-*.ipynb` 
([latex.py:143](https://github.com/takluyver/bookbook/blob/master/bookbook/latex.py)), 
lexicographically sorted. My convention uses lexicographic sorting, also. 
However, instead of that glob, it aggregates all file that ending with 
`.ipynb` which do not begin with `_`. This lets me name files for inclusion as 
`###_Title_of_Notebook.ipynb`.  I think this is convenient because: 

1) My eyes don't see the underscores; 
2) You can produce formal titles by `name.replace('_', ' ')`, stripping (optional) number prefix;
3) There are no spaces to worry about when performing shell actions.

# Ideas for Conventions

- All bibliography files are in `.bib` files
- You can export a flattened bibliography
- You can namespace a bilbiography by directory paths
- You can check for probable duplicates (simplify)
- You can add a link to the file (with link checking)
    - `/file
    - `/realtive'
- You can search and compile searching

# Ideas for Bibliography Tools

- add code to do SHA1 filename collision checking
- add code to export flattend bibliography string
- add code to lookup bibliography by relative and absolute directory lookup
- add code to return path to file for an ID if it exists
- add directory watching for online-database compilation
- add implicit checking in _bib folders for associated files matching the id
- add textual searching to your pdf files

