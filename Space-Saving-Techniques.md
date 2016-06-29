# Space Saving Techniques

## Use Times Instead

```tex
\usepackage{mathptmx}
```

## References

### Smaller Font Size for References

```tex
{\footnotesize
\bibliography{bibfile}}
```

### Remove Space Between Bibliography Entries

```tex
% saves almost half a page by removing space between references
\let\oldbibliography\thebibliography \renewcommand{\thebibliography}[1]{%
   \oldbibliography{#1}%
   \setlength{\itemsep}{0pt}%
}
```

