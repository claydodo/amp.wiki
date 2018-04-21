Amp is an re-design attempt of AmpersandJS, expecting to provide a new solid data model and, if possible, a new MVC framework. 

In my opinion, while popular MVVM libs like React and Vue bring many amazing features and greatly simplify front-end developing, they lack a well-defined, class-like data-model (such as Ampersand.State) from the beginning. For data-rich applications, MVC framework like Ampersand which piles up from the ground with neatly organized data-model, is more data-friendly, especially when it's backed by dozens of restful APIs. But there are still a lot of things to be improved in Ampersand, yet its development is almost stopped. New blood is required in the MVC world.

The first thing to be re-designed and implemented is `amp.State` and its companion `amp.Collection`, with the following features (many of which inherits from Ampersand's State and Collection):

* Observable.
* Nestable (Get rid of the built-in prop type limitation, that is, any State or Collection class can be used as a prop field directly). Since `State` is like a key-value mapping object, `Collection` is like an array, nesting combination of them would provide a mechanism for creating data structure as flexible as JSON, well-defined and observable.
* If possible, provide a simpler way for derived property definition, eliminating usage of `deps` of `Ampersand.State`.
* Setters for derived property, that is, two-way modification of derived property.
* ES6 compatible. Based on ES6 Class if possible.

If possible, provide a wrapper class which wraps a State object into a Vuex compatible stuff. 