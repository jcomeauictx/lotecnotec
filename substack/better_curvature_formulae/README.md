# Curvature formulae
Further experiences with Eric FEtruther

While I realize my previous Flat Earth related article on the Coriolis effect was flawed, and I haven't yet come up with a good approach to salvaging it, my continuing conversations with Eric FEtruther on his Facebook wall have given me another opportunity for elucidating the mathematics of a globe earth.

He was using the h=8d<sup>2</sup> formula to calculate hidden height `h` in inches for a distance `d` in miles, which neglects both observer height and atmospheric refraction, and in any case is clearly a parabolic function. I objected that its inaccuracy becomes obvious at about 300 miles, and catastrophic past 1000. His response was something like "OK, well, give me a better formula."

The tl;dr, for those who'd rather not wander into the mathematical woods, is: hidden = (d - 1.323 &times; sqrt(h))<sup>2</sup> / 1.75, where `d` is in miles, and both `h` and `hidden` are in feet. `h` is the height of the observer's eyes (or camera) above sea level.

The source of the "magic numbers" 1.75 and 1.323: 1.323 is the approximate square root of 1.75, and 1.75 comes from earth's average radius of 3959 miles, multiplied by the standard refraction adjustment of 7/6, converted to feet: `3959 * 7/6` yields 4618.8333.


As it turns out, after doing the math myself, I was way off. Not only does the parabolic function map very closely to the spherical for 35 degrees, which is 2100 nautical miles (about 2415 statute miles, nmi &asymp; 1.15 mi), the inaccuracies introduced actually soften, rather than enhance, the effect of curvature. In other words, using a parabolic formula yields less hidden height than actually occurs, as shown in the illustration below.

![divided great circle and corresponding parabola](images/compare.png).
