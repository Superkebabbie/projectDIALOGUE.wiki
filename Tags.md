To write your dialogue you will be writing an XML file. This is a structured text file that will be used by the filter to read your dialogue. For the filter to know what each bit of text in the file represents we make use of tags. As very basic example of a tag is as follows: 

    <t>Hello World!</t>

The filter knows that the text between \<t\> and \</t\> is to be printed as pure text, and nothing fancy. More complicated tags are of course used, but this shows the basic construct of a tag.

Each tag also has associated parameters(?) that can tweak the behaviour of the tag. For instance the \<t\> tag can have an associated colour to overwrite whatever the default is at that moment. These are all found at the appropriate page for each tag.

Tags that are available to shape your dialogue are as follows:
* [[collection|Collection]] 
* [[dialogue|Dialogue]]
* [[option|Option]]
* [[command|Command]]
* [[t|Text]]
* [[pause|Pause]]
* [[wrap|Wrap]]