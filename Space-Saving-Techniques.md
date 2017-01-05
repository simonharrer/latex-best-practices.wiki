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

### Shorten a paragraph

```tex
% import
\usepackage{microtype}
\SetExpansion
[ context = sloppy,
stretch = 30,
shrink = 36,
step = 1 ]
{ encoding = {OT1,T1,TS1} }
{ }
%source: http://tex.stackexchange.com/a/280936/9075

% use
{\microtypecontext{expansion=sloppy}
This text shrinks a bit more to help saving a line if only one word is put in the last line of the paragraph.
}

```