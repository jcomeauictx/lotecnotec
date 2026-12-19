all: images/compare.png
%: %.ps
	gs -dNOSAFER -- $< 1
images/%.png: %.ps
	gs -q -dNOSAFER -dBATCH -dNOPAUSE -sDEVICE=png16m -sOutputFile=$@ -- $< 1
