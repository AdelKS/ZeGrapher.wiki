### Farther in the future features
- Subplots export : make it possible for example to export a 4x4 figure. Matplotlib's [subplots](https://matplotlib.org/gallery/subplots_axes_and_figures/subplots_demo.html) feature
- Use QML to redo part of the GUI to use Material Design theme

### Not started
* Have many pins in the data window, to show more than one curve per data window

* Have an 'add pins' button at the right of the pin pane
  * Make styling options on a per-pin basis in the data window
  * Change the fitting accordingly:
  * Fit the data pointed by pins _or_ fit a selected pair of columns ?- 

* Draw legends on export
  * figure out where to input the legend text for each mathematical object
  * add options to where to position them
  * figure out styling options

* Recode the math expression parsing and evaluation
  * Allow variables that involve digits in their name (not in the beginning though)
  * Allow implicit multiplication

* Allow adding arbitrary math objects with arbitrary names
  * Maybe involve some big code change, that has been started in the "restructuring" branch

* Take into account hardware considerations for computing a numerical derivative, ref [here](https://en.wikipedia.org/wiki/Numerical_differentiation)

