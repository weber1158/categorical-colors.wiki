## Documentation

### **cat_colors**
Categorical colors

SYNTAX

```matlab
cat_colors(palette)
cat_colors(palette,N)
C = cat_colors(___)
```

INPUTS
* `palette` - [text] Name of color palette
* `N` - [integer] Number of colors

OUTPUTS
* `C` - [N-by-3 numeric matrix] RGB matrix of colors

PALETTES

|Name|Size|Reference|
|---|--:|---|
| `'accent'` | 8x3 | Brewer (2004) |
| `'dark2'` | 8x3 | |
| `'paired'` | 12x3 | |
| `'pastel1'` | 9x3 | |
| `'pastel2'` | 8x3 | |
| `'set1'` | 9x3 | |
| `'set2'` | 8x3 | |
| `'set3'` | 12x3 | |
| | |
| `'acton'` | 100x3 | Crameri et al. (2020) |
| `'bamako'` | 100x3 | |
| `'batlow'` | 100x3 | |
| `'batlowKS'` | 100x3 | |
| `'batlowWS'` | 100x3 | |
| `'bilbao'` | 100x3 | |
| `'buda'` | 100x3 | |
| `'davos'` | 100x3 | |
| `'devon'` | 100x3 | |
| `'glasgow'` | 100x3 | |
| `'gray'` | 100x3 | |
| `'hawaii'` | 100x3 | |
| `'imola'` | 100x3 | |
| `'lajolla'` | 100x3 | |
| `'lapaz'` | 100x3 | |
| `'lipari'` | 100x3 | |
| `'navia'` | 100x3 | |
| `'naviaWS'` | 100x3 | |
| `'nuuk'` | 100x3 | |
| `'oslo'` | 100x3 | |
| `'tokyo'` | 100x3 | |
| `'turku'` | 100x3 | |

---

### **cat_colorbar**
Categorical colorbar

SYNTAX

```matlab
cat_colorbar(C,labels)
cat_colorbar(C,labels,order)
cb = cat_colorbar(___)
```

INPUTS
* `C` - [N-by-3 numeric array] RGB matrix of categorical colors
* `labels` - [text] List of names corresponding to each color
* `order` - [logical] Colorbar order (set to `false` to flip the colorbar)

OUTPUTS
* `cb` - [colorbar] Handle to the colorbar object


## References
[1] Brewer, C. M. (2004). Colorbrewer2. https://colorbrewer2.org/

[2] Crameri, F., Shephard, G. E., & Heron, P. J. (2020). The misuse of colour in science communication. *Nature Communications*, 11(1), 5444. https://doi.org/10.1038/s41467-020-19160-7
