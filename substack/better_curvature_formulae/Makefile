all: images/compare.png
%: %.ps
	gs -dNOSAFER -- $< 1
images/%.png: %.ps Makefile
	gs -q -dNOSAFER -dBATCH -dNOPAUSE \
	 -sDEVICE=png16m \
	 -dDEVICEWIDTHPOINTS=612 \
	 -dDEVICEHEIGHTPOINTS=264 \
	 -dFIXEDMEDIA \
	 -sOutputFile=$@ -- $< 1
