## **cat_colors**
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

|Palette|Size|Reference|
|:--|--:|:--|
| 'accent' | 8x3 | Brewer (2004) |
| 'dark'  | 8x3 | |
| 'paired' | 12x3 | |
| 'pastel'  | 9x3 | |
| 'pastel2' | 8x3 | |
| 'set'  | 9x3 | |
| 'set2' | 8x3 | |
| 'set3' | 12x3 | |
| | |
| 'acton' | 100x3 | Crameri et al. (2020) |
| 'bamako' | 100x3 | |
| 'batlow' | 100x3 | |
| 'batlowK'  | 100x3 | |
| 'batlowW'  | 100x3 | |
| 'bilbao' | 100x3 | |
| 'buda' | 100x3 | |
| 'davos' | 100x3 | |
| 'devon' | 100x3 | |
| 'glasgow' | 100x3 | |
| 'gray' | 100x3 | |
| 'hawaii' | 100x3 | |
| 'imola' | 100x3 | |
| 'lajolla' | 100x3 | |
| 'lapaz' | 100x3 | |
| 'lipari' | 100x3 | |
| 'navia' | 100x3 | |
| 'naviaW'  | 100x3 | |
| 'nuuk' | 100x3 | |
| 'oslo' | 100x3 | |
| 'tokyo' | 100x3 | |
| 'turku' | 100x3 | |
| | |
| 'bold' | 10x3 | Liu (2024) |
| 'colorblind' | 6x3 | Wong (2011) |
| 'prism' | 10x3 | Liu (2024) |
| 'tab'| 10x3 | |
| 'tab20' | 20x3 | |
| 'vivid' | 10x3 | |

EXAMPLE

```matlab
rng(8)
y1 = movmean(rand([1 100]),15);
y2 = y1 + movmean(rand([1 100]),15)./2;
y3 = y2 + movmean(rand([1 100]),15) - 0.2;
y4 = y1.^2 + movmean(rand([1 100]),15) + 0.6;
Y = [y1' y2' y3' y4'];
figure(1)
plot(Y,'LineWidth',2)
C = cat_colors('dark');
colororder(C)
```

![Categorical colorbar example](https://github.com/weber1158/categorical-colors/blob/main/Images/cat_colors_example.png)

---

## **cat_colorbar**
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

EXAMPLE

```matlab
rng(13)
Y = abs(rand([1 7])*10);
figure(2)
barh(1,Y,'grouped')
yticklabels([]), set(gca,'TickDir','none')
co=colororder(cat_colors('set3'));
labels = {'Y1','Y2','Y3','Y4','Y5','Y6','Y7'};
cb=cat_colorbar(co,labels,false);
```

![Categorical colorbar example](https://github.com/weber1158/categorical-colors/blob/main/Images/cat_colorbar_example.png)

## References
[1] Brewer, C. M. (2004). Colorbrewer2. https://colorbrewer2.org/

[2] Crameri, F., Shephard, G. E., & Heron, P. J. (2020). The misuse of colour in science communication. *Nature Communications*, *11*(1), 5444. https://doi.org/10.1038/s41467-020-19160-7

[3] Liu, Z. / slandarer (2024). 200 colormap. MATLAB Central File Exchange. https://www.mathworks.com/matlabcentral/fileexchange/120088/

[4] Wong, B. Points of view: Color blindness. *Nat Methods* *8*, 441 (2011). https://doi.org/10.1038/nmeth.1618
