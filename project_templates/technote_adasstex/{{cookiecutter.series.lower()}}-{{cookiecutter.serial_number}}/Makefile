DOCTYPE = {{ cookiecutter.series.upper() }}
DOCNUMBER = {{ cookiecutter.serial_number }}
DOCNAME = $(DOCTYPE)-$(DOCNUMBER)
# Directory for the flattened submission version made by 'make flat'
FLATDIR = forADASS
# Directories whose contents (e.g. figures) are copied flat into $(FLATDIR).
# Reference figures without the directory prefix and add ./ and ./figures/
# to \graphicspath in the .tex file so both builds find them.
SUBDIRS = figures
# Command used to build the paper inside $(FLATDIR)
FLATBUILD = latex $(DOCNAME) && bibtex $(DOCNAME) && latex $(DOCNAME) && latex $(DOCNAME) && dvipdf $(DOCNAME)
# lsst-texmf bibliographies searched for the citations used in the paper
TEXMFBIBS = lsst.bib lsst-dm.bib refs_ads.bib refs.bib books.bib ivoa.bib

# Google sheet behind the author signup form, used by 'make authors.yaml' and
# .github/workflows/authorsupdate.yaml - see "I want a paper signup sheet" in
# lsst-texmf/docs/authordb.rst. AUTHOR_SHEET_ID is the long id in the sheet URL,
# AUTHOR_SHEET_RANGE the tab!range and AUTHOR_ID_COL the 0-based column of the
# AuthorID (column E is 4).
AUTHOR_SHEET_ID = SET_ME
AUTHOR_SHEET_RANGE = Form Responses 1!A2:E1000
AUTHOR_ID_COL = 4

tex = $(filter-out $(wildcard *acronyms.tex) , $(wildcard *.tex))

GITVERSION := $(shell git log -1 --date=short --pretty=%h)
GITDATE := $(shell git log -1 --date=short --pretty=%ad)
GITSTATUS := $(shell git status --porcelain)
ifneq "$(GITSTATUS)" ""
	GITDIRTY = -dirty
endif

export TEXMFHOME ?= lsst-texmf/texmf
# Absolute path to lsst-texmf, passed to flatten.py by make flat
TEXMFABS := $(abspath $(TEXMFHOME))

# Helper scripts are run with uv (CI installs it with pip install uv)
UV_RUN = uv run

#asp tex is a bit odd so latexml fails .. 
$(DOCNAME).pdf: $(tex) meta.tex local.bib authors.tex acronyms.tex
	latex $(DOCNAME)
	bibtex $(DOCNAME)
	latex $(DOCNAME)
	latex $(DOCNAME)
	dvipdfm $(DOCNAME)
	dvipdf $(DOCNAME)


# Acronym tool allows for selection of acronyms based on tags - you may want more than DM
acronyms.tex: $(tex) myacronyms.txt
	$(TEXMFHOME)/../bin/generateAcronyms.py -t "DM" $(tex)

authors.tex:  authors.yaml
	$(UV_RUN) python $(TEXMFHOME)/../bin/db2authors.py --mode adass > authors.tex 

.PHONY: clean
clean:
	latexmk -c
	rm -f $(DOCNAME).bbl
	rm -f $(DOCNAME).pdf
	rm -f meta.tex
	rm -f authors.tex authors.txt authors.csv
	rm -rf $(FLATDIR) lander

# Author list in arXiv format - paste into the arXiv submission form
authors.txt: authors.yaml
	$(UV_RUN) python $(TEXMFHOME)/../bin/db2authors.py -m arxiv > authors.txt

# Rebuild authors.yaml from the author signup form (needs client_secret.json and
# token.pickle). Add --builder to put the Rubin builder paper as first author.
authors.yaml:
	@if [ "$(AUTHOR_SHEET_ID)" = "SET_ME" ]; then \
		echo "Set AUTHOR_SHEET_ID in the Makefile to use the author signup form"; \
		exit 1; \
	fi
	python3 $(TEXMFHOME)/../bin/makeAuthorListsFromGoogle.py --signup $(AUTHOR_ID_COL) -p $(AUTHOR_SHEET_ID) "$(AUTHOR_SHEET_RANGE)"

# Flatten the paper into $(FLATDIR) for journal or arXiv submission:
# one .tex file with all \input files expanded, a bibliography holding only
# the entries cited, plus the class, style and figure files needed to build it.
.PHONY: flat
flat: $(DOCNAME).pdf
	$(UV_RUN) python $(TEXMFHOME)/../bin/flatten.py $(DOCNAME) -d $(FLATDIR) -s $(SUBDIRS) \
		-t $(TEXMFABS) -b $(TEXMFBIBS) --build "$(FLATBUILD)"

# lander (landing page upload) runs in its own virtual environment because it
# needs old versions of setuptools and six; used by the GitHub action.
.PHONY: lander
lander:
	uv venv --clear lander
	. lander/bin/activate && \
	uv pip install --python lander/bin/python -r requirements-lander.txt && \
	lander --upload --pdf $(DOCNAME).pdf --ltd-product {{ cookiecutter.series.lower() }}-{{ cookiecutter.serial_number }} --title "{{ cookiecutter.title }}" --handle "$(DOCNAME)" --lsstdoc "$(DOCNAME).tex"

.FORCE:

meta.tex: Makefile .FORCE
	rm -f $@
	touch $@
	echo '% GENERATED FILE -- edit this in the Makefile' >>$@
	/bin/echo '\newcommand{\lsstDocType}{$(DOCTYPE)}' >>$@
	/bin/echo '\newcommand{\lsstDocNum}{$(DOCNUMBER)}' >>$@
	/bin/echo '\newcommand{\vcsRevision}{$(GITVERSION)$(GITDIRTY)}' >>$@
	/bin/echo '\newcommand{\vcsDate}{$(GITDATE)}' >>$@
