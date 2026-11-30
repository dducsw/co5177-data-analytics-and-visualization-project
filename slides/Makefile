# Makefile for CO5177 LaTeX Presentation Slides (Beamer)
# Usage:
#   make init NAME=final        # Scaffold slides/final/ from starter/
#   make build TARGET=final     # Compile slides/final/slide.tex -> slide.pdf
#   make check TARGET=final     # Build and check for undefined references / warnings
#   make watch TARGET=final     # Auto-recompile slides/final/slide.tex on changes
#   make clean TARGET=final     # Remove LaTeX/Beamer auxiliary files in slides/final/
#   make template               # Compile the upstream reference in slides/template/

TARGET ?= starter
NAME ?=
LATEXMK = latexmk -pdf -interaction=nonstopmode -halt-on-error

# Resolve main entry file: slide.tex (starter/derived) or main.tex (upstream template)
MAIN = $(if $(wildcard $(TARGET)/slide.tex),slide,$(if $(wildcard $(TARGET)/main.tex),main,))

.PHONY: help init build watch check clean distclean template

help:
	@echo "Targets:"
	@echo "  make init NAME=<name>       Create slides/<name>/ from slides/starter/"
	@echo "  make build TARGET=<name>    Compile slides/<name>/slide.tex (or main.tex)"
	@echo "  make watch TARGET=<name>    Auto-recompile slides/<name>/ on changes"
	@echo "  make check TARGET=<name>    Compile, show PDF summary, and check log for errors/refs"
	@echo "  make clean TARGET=<name>    Clean LaTeX/Beamer aux files in slides/<name>/"
	@echo "  make distclean TARGET=<name> Clean aux files and remove generated PDF"
	@echo "  make template               Compile slides/template/main.tex"

init:
	@test -n "$(NAME)" || (echo "Error: specify NAME=<slide_name>, e.g. make init NAME=final" && exit 1)
	@test ! -d "$(NAME)" || (echo "Error: slides/$(NAME) already exists" && exit 1)
	cp -r starter "$(NAME)"
	@echo "Created slides/$(NAME)/ from starter/. Edit slides/$(NAME)/slide.tex and sections/*.tex."

build:
	@test -n "$(MAIN)" || (echo "Error: neither $(TARGET)/slide.tex nor $(TARGET)/main.tex found" && exit 1)
	cd "$(TARGET)" && $(LATEXMK) $(MAIN).tex

watch:
	@test -n "$(MAIN)" || (echo "Error: neither $(TARGET)/slide.tex nor $(TARGET)/main.tex found" && exit 1)
	cd "$(TARGET)" && latexmk -pdf -pvc -interaction=nonstopmode $(MAIN).tex

check: build
	@if command -v pdfinfo >/dev/null 2>&1; then \
		echo "=== PDF Summary ==="; \
		pdfinfo "$(TARGET)/$(MAIN).pdf" | grep -E "Pages|Page size"; \
	fi
	@echo "=== Reference & Citation Errors ==="
	@if grep -qE "LaTeX Warning: (Reference|Citation).*undefined|There were undefined references|Citation .* undefined" "$(TARGET)/$(MAIN).log"; then \
		grep -nE "LaTeX Warning: (Reference|Citation).*undefined|There were undefined references|Citation .* undefined" "$(TARGET)/$(MAIN).log"; \
		exit 1; \
	else \
		echo "None"; \
	fi
	@echo "=== Layout Overflow Warnings (Overfull hbox/vbox) ==="
	@grep -nE "Overfull \\\\(hbox|vbox)" "$(TARGET)/$(MAIN).log" || echo "None"
	@echo "OK: $(TARGET)/$(MAIN).pdf built cleanly with no undefined references."

clean:
	@test -d "$(TARGET)" || (echo "Error: $(TARGET) not found" && exit 1)
	cd "$(TARGET)" && latexmk -c && rm -f *.nav *.snm *.vrb *.bcf *.run.xml *-blx.bib

distclean: clean
	@if [ -n "$(MAIN)" ]; then rm -f "$(TARGET)/$(MAIN).pdf"; fi

template:
	$(MAKE) build TARGET=template
