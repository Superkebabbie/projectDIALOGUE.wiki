# Welcome to the project DIALOGUE wiki!

This wiki serves as documentation and guide for how to use projectDIALOGUE. For an introduction as to what it is and download links, refer to the [site](https://superkebabbie.github.io/projectDIALOGUE/).

### How to read the wiki
As can be seen in the sidebar to the right, the wiki has three categories of pages, two of which correspond to the different parts you can use in your XML-files. The rest is mostly guides, the homepage and other helpful stuff we decided to write down.

**Elements** and **Attributes** are both XML terms and will be used freely throughout this wiki, so we'll quickly define what they are here. Nonetheless it is assumed for this script that you have an understanding of XML. Don't worry, there are plenty of good guides online and once you understand the structure you understand project DIALOGUE.

**Elements** are the parts of which an XML tree is made. They have a opening (`<tag>`) and a closing tag (`</tag>`), and within them they may contain more elements, or plain text. The _tag_ is the string between the angled brackets, and can be anything. Just be sure to close the element with a matching closing tag using the same string just with a `/` in front of it.

Elements can have **attributes**. Think of it as a property of that element. For example, attributes are used in project DIALOGUE to define the colour of a text as follows: `<t col="blue">Hello world!</t>`. This is a [text](Text) element that contains a line of text to be printed, namely "Hello world!". `col` is an attribute, and it is set to "blue". This means that the text, when printed, will be printed in blue. Note that the value of an attribute always has to be written between quotation marks.

As mentioned, tags and attribute names can be anything. XML was not developed for any particular application, it does not define names that have certain uses. This is why it is excellent for project DIALOGUE, because we could define everything to our needs. This does mean you need this wiki to know which tags and attributes we have defined.

Now, onto pages. The element and attribute pages all have a similar structure. At the top it will show the tag or attribute name, resp. This is the exact name that you need to use in you XML files. Below will be a description of what it does and sometimes how it does it. Following that are lists that define which attributes go in which elements and which elements go in which elements. At the very bottom will be an example of how it is used.

Note that examples sometimes do not run 'out of the box'. This is because all elements need to be at least within a [`dialogue element`](Dialogue) that is in turn within a [`collection element`](Collection).

These pages will show you focused explanation of each element and tag and hopefully are helpful in troubleshooting problems, but they were not designed to completely explain how project DIALOGUE in its entirety was designed. If this is your first time using the system we recommend the explanation of that [here](The-Basics).