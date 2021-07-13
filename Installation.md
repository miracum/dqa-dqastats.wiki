# Install `tinytex` and required packages

```r
install.packages("tinytex")
tinytex::install_tinytex()

# update
tinytex::tlmgr_conf()

# define required packages
tex_pkg <- c(
    "amsfonts",  
    "amsmath",  
    "atveryend",  
    "babel",  
    "babel-german",  
    "caption",  
    "colortbl",  
    "dehyph-exptl",  
    "ec",  
    "environ",  
    "epstopdf-pkg",  
    "etoolbox",
    "float",  
    "geometry",  
    "graphics",  
    "graphics-def",  
    "hycolor",  
    "hyperref",  
    "hyphen-german",  
    "iftex",  
    "koma-script",  
    "latex-graphics-dev",  
    "latexconfig",  
    "lm",  
    "makecell",  
    "multirow",  
    "oberdiek",  
    "pdfcrop", 
    "pdflscape",  
    "tabu",  
    "tex-gyre-math",  
    "texlive-scripts",  
    "threeparttable",  
    "threeparttablex",  
    "titling",  
    "tools",  
    "trimspaces",  
    "ulem",  
    "varwidth",  
    "wrapfig",  
    "ulem",  
    "url",  
    "xcolor"
)

# install packages
tinytex::tlmgr_install(pkgs = tex_pkg)
tinytex::tlmgr_update()
```

# Install `DQAstats`

```r
install.packages("remotes")
remotes::install_github("miracum/dqa-dqastats")
```