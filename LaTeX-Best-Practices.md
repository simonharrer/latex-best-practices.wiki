# At the very beginning

```latex
\RequirePackage[l2tabu, orthodox]{nag} % detect deprecated use of latex packages and commands
```

# During writing

```latex
\usepackage[notref,notcite]{showkeys} % useful when writing the paper
```
# Commands to find issues faster

```latex
\overfullrule=2cm % allows to find overfull hboxes much quicker
```

# Inspirational Quotes

```latex
% import
\usepackage{epigraph}

% use
\chapter{Background}
% optionally, use \epigraphhead[30]{\epigraph...} to put the epigraph above the chapter name
\epigraph{If I have seen further, it is by standing on the shoulders of giants.}{\emph{Isaac Newton}}
```

# Custom Counters and References

```latex
% import
\usepackage{xspace}

% tip by http://tex.stackexchange.com/a/73710/9075
\makeatletter
 \renewcommand{\labelname}[1]{% \labelname{<stuff>}
  \def\@currentlabelname{#1}}%
\makeatother
```

```latex
% commands
\newcounter{requirement}
\newcommand{\requirement}{%
\refstepcounter{requirement}% increment <requirement> counter and make it referable
R\therequirement% output R<requirement> 
\labelname{R\therequirement}% ensure that \nameref will use R<requirement> as its full name
\xspace% no space gaps
}

% usage
\requirement\label{req:fast-tests} % R1
\requirement\label{req:make-world-a-better-place} % R2

\nameref{req:fast-tests} % R1 (but as a reference to the place where the requirement has been defined)
\ref{req:fast-tests} % 1
\nameref{req:make-world-a-better-place} % R2
\ref{req:make-world-a-better-place} % 2
```

I could have created the label as part of the macro, but then, most LaTeX editors will not be able to code complete these labels as they cannot determine that any passed parameters are labels. Moreover, [textools](https://github.com/simonharrer/textools) can detect these labels and check whether they are unused.

# Tables

```latex
% import
\usepackage{booktabs}

% use
\begin{tabular}{rl}
	\toprule
	\textbf{name} & \textbf{version} \\ 
	\midrule
	tool A & 1.0\\
	tool B & 5.3\\
	tool C & 4.0\\
	\bottomrule
\end{tabular}
```

# Packages which simply help always

```latex
\usepackage{warning} % for warning messages
\usepackage{refcheck} % show unused labels
\usepackage{strict} % check for not using undefined environments

\usepackage{microtype} % nicer output
\usepackage{hfoldsty} % nicer output
\usepackage{lmodern} % use the modern fonts
\usepackage{charter} % use the charter font

\usepackage[ngerman,USenglish]{babel} % language selection
\usepackage[T1]{fontenc} % western languages encoding
\usepackage[utf8]{inputenc} % set encoding to UTF-8
```

# TODOs

```latex
% import
\usepackage{todonotes}

% usage
\todo{TODO as a margin block}
\todo[inline]{TODO within the text}
\missingfigure{Description of missing figure}

\listoftodos
```

# URLs and references

```latex
\usepackage[hyphens]{url} % detection of urls
\usepackage{hyperref} % should be imported after all other packages as it changes a lot
\usepackage[all]{hypcap} % Adjusting the anchors of captions
\usepackage[hyperpageref]{backref} % add backlinks from the references to the cited pages
\usepackage[capitalise,nameinlink]{cleveref} % always prepend the correct type before each reference
```

# Quotations

```latex
\usepackage[strict=true,english=american]{csquotes}
```

# Acroynms

```latex
% import
\usepackage[printonlyused,withpage]{acronym}

% usage list
\begin{acronym}
  \acro{API}{Application Programming Interface}
\end{acronym}

% usage in text
\ac{API} % API, show full if first use
\acf{API} % always Application Programming Interface (API)
\acp{API} % APIs, show full if first use
\acfp{API} % always Application Programming Interfaces (APIs)
\acs{API} % always API
```
# Keywords besides paragraph

```latex
% import
\usepackage{marginnote} % notes on the margin of the page

% ensures this is always correctly aligned
% see http://tex.stackexchange.com/questions/16141/align-marginpar-with-beginning-of-paragraph
\let\brokenmarginnote\marginnote
\renewcommand{\marginnote}[1]{\hspace{0pt}\brokenmarginnote{#1}}

% usage
\marginnote{This is put right next to the paragraph}
```

# Special Commands

```latex
% user stories
\newcommand{\userstory}[3]{\textbf{As a} #1, \textbf{I want to} #2 \textbf{so that I can} #3.}


```
