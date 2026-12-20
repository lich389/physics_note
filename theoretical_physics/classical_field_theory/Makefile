# Makefile for Chinese LaTeX book project

OUTDIR = build
PDF = $(OUTDIR)/Classical_Field.pdf
TEX = xelatex
BIB = bibtex
SRC = Classical_Field.tex

all: $(PDF)

$(PDF): $(SRC) refs.bib
	mkdir -p $(OUTDIR)
	$(TEX) -output-directory=$(OUTDIR) $(SRC)
	$(BIB) $(OUTDIR)/$(basename $(SRC))
	$(TEX) -output-directory=$(OUTDIR) $(SRC)
	$(TEX) -output-directory=$(OUTDIR) $(SRC)

clean:
	rm -f $(OUTDIR)/*.aux $(OUTDIR)/*.log $(OUTDIR)/*.toc $(OUTDIR)/*.out $(OUTDIR)/*.gz $(OUTDIR)/*.fls $(OUTDIR)/*.fdb_latexmk $(OUTDIR)/*.synctex\(busy\) $(OUTDIR)/*.bbl $(OUTDIR)/*.blg

distclean: clean
	rm -f $(PDF)