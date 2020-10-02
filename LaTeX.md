# Overleaf

Overleaf is great, especially for collaborating with your supervisor. It provides a google-docs type interface and deals with all the annoying parts of LaTeX for you. However for large documents, or when your images have too many components it can compile very slowly.

# Local

[https://www.latex-project.org/get/](https://www.latex-project.org/get/)

Compiling LaTeX locally is (almost certainnly) faster and won't be affected by your wifi or the Overleaf server going down.

However, you will have to deal with all the bunf files that LaTeX produces, and stop LaTeX complaining about errors. An example of doing this is given below. You will need to run `mkdir aux` and `mkdir output` before you run this script.

```
# !/bin/bash
# file based on answer:
# https://tex.stackexchange.com/questions/140845/how-can-i-ignore-latex-error-while-compiling

# options: [main, proposal, presentation]
filename=report #presentation #report # main # presentation

mv aux/${filename}.lo* aux/${filename}.aux aux/${filename}.ilg .
mv aux/${filename}.ind aux/${filename}.toc .
mv aux/${filename}.bbl aux/${filename}.blg .
mv aux/${filename}.out aux/${filename}.asc .
mv aux/${filename}.snm aux/${filename}.fls aux/${filename}.run.xml .
mv aux/${filename}.nav aux/${filename}.dvi aux/${filename}.fdb_latexmk .
mv aux/${filename}.vrb  aux/${filename}-blx.bib .

pdflatex --interaction nonstopmode --shell-escape ${filename}.tex # >/dev/null
makeindex -c -s myindex.ist ${filename}.idx
bibtex ${filename} #>/dev/null
makeindex -c -s myindex.ist ${filename}.idx 
pdflatex  --interaction nonstopmode  --shell-escape ${filename}.tex #>/dev/null


mv ${filename}.lo* *.aux ${filename}.ilg ${filename}.ind ${filename}.toc aux/
mv ${filename}.bbl ${filename}.blg ${filename}.out *.asc aux/
mv *.snm *.fls *.run.xml *.nav *.dvi *.fdb_latexmk *.vrb aux/
mv *-blx.bib aux/
mv *.pdf output/

```

