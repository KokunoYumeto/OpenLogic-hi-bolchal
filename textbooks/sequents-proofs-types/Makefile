# सीक्वेंट, सबूत, टाइप
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: spt-screen-hi-bolchal.pdf spt-print-hi-bolchal.pdf spt-print-cover-hi-bolchal.pdf index.html

print: spt-print-hi-bolchal.pdf spt-print-cover-hi-bolchal.pdf

# the cover reads the number of pages of the print version
spt-print-cover-hi-bolchal.pdf: spt-print-hi-bolchal.pdf

%-hi-bolchal.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html spt-screen-hi-bolchal.pdf
	convert spt-screen-hi-bolchal.pdf[0] spt.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c spt-screen.tex spt-print.tex spt-print-cover.tex
