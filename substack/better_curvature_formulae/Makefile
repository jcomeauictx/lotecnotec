all: compare.png
%: %.ps
	gs -dNOSAFER -- $< 1
%.png: %.ps
	convert $< $@
