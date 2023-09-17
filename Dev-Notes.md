9/16:

* Working on adding a bunch of random physics constants. The goal isn't to be an encyclopedia, but it finds weird corner cases to fix.

* For example, the autocollapse was reducing the Big G gravitational constant (`6.67430 * 10^-11 newton meter^2 / kilogram^2`) into `Gray`, since that is an even more compact representation. Some times like `Gray` shouldn't be used in auto-reductions, so that has been removed [if you need it, you can force convert to it].