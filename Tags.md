To write your dialogue you will be writing an XML file. This is a structured text file that will be used by the filter to read your dialogue. For the filter to know what each bit of text in the file represents we make use of tags. A very basic example of a tag is as follows: 

    <t>Hello World!</t>

The filter knows that the text between \<t\> and \</t\> is to be printed as pure text, and nothing fancy. More complicated tags are of course used, but this shows the basic construct of a tag.

#### Parameters
Each tag also has associated parameters(?) that can tweak the behaviour of the tag. For instance the \<t\> tag can have an associated colour to overwrite whatever the default is at that moment. These are all found at the appropriate page for each tag.
    
    <t col="blue">This is some blue text.</t>

#### Wrapping tags
Most tags however act over multiple lines, these are also referred to as wrappers. Any parameters set within such a wrapper are the default for any tag inside. These can always be overwritten by the innner-tag of course.

    <dialogue num="1" col="red" name="Example">
      <t>This is now red text.</t>
      <t col="blue">But this is still blue.</t>
    </dialogue>

Tags that are available to shape your dialogue are as follows:
* [[collection|Collection]] 
* [[dialogue|Dialogue]]
* [[option|Option]]
* [[command|Command]]
* [[t|Text]]
* [[pause|Pause]]
* [[wrap|Wrap]]