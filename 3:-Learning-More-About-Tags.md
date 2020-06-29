Here, i'll give a brief overview of tags and how they work for BiomesKit.

Firstly, tags come in a few different types.
* Bools: Bool tags accept either True or False as inputs.
* Floats: Float tags accept a numeric value. These can accept fractions.
* Integers: Integer tags accept a numeric value. Be careful, though. You can't use fractions on these!
* Strings: String tags accept anything you write, in theory. In practice, though, a string tag here will expect a filepath, and won't understand anything else.
* Enumeration: Enumeration tags are weird. They accept words, but act like they're numbers! This is how the game knows that mountains are bigger than hills.
* List: List tags, as the name implies, are lists. List tags will accept specific kind of inputs, but each list tag is unique. Fun fact: the BiomesKit modExtension is actually one big list tag!

So that's the type of tags you can expect to see. Next up: **A Full List of BiomesKit Tags**