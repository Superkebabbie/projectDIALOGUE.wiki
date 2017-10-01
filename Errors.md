_If you've broken something, you've come to the right place._

Project DIALOGUE has a few errors built-in that MCEdit will show if something went wrong. This page will explain them, so that you can figure out what happened and how to fix it. If this page does not help you and you are convinced something is not acting like it should, you might want to start an issue [here](https://github.com/Superkebabbie/projectDIALOGUE/issues).

## project DIALOGUE errors

### Could not find support files! Make sure the projectDIALOGUE folder is in the 'stock-filters' folder of MCEdit!
This error occurs if the system could not find the files that are in the projectDIALOGUE folder of the downloadable zip. To fix this, make sure that `projectDIALOGUE.py` and the `projectDIALOGUE` folder are both in MCEdit's `stock-filters` folder, and that the `projectDIALOGUE` folder contains `__init__.py`, `ElementPath.py` and `ElementTree.py`.

This error might also occur in the form of `failed to import ElementTree` or `no module called ElementTree`. The fix is the same.

### Missing required attribute 't' in option at line _n_
As explained in the [option](Option) page, the option element requires a `t` attribute to define the clickable text. If this attribute is missing, you'll get this error. Add it (and check that you didn't make a typo or forgot the quotation marks around the text), and everything should be fine.

### Invalid element of type '_x_' in '_e_' at line _n_.
This error occurs when an element has a child that is now allowed there. _x_ will be the element that is not allowed, _e_ refers to the element in which it occurs and _n_ gives you the line number of this element so you can quickly find the troublemaker.

Make sure to use the pages on this wiki to check which children are allowed where!

### Warning: encountered unknown formatting code _c_ in 't' at line _n_
This error occurs when you've used Minecraft's formatting codes - as explained [here](Text) - but the character following the section sign was not supported. All characters that are supported by Minecraft are supported by project DIALOGUE, and you can find all of them [here](https://minecraft.gamepedia.com/Formatting_codes). Make sure you use one of them.

## eTree errors
These are errors that occur in [eTree](https://docs.python.org/2/library/xml.etree.elementtree.html), a support package used by project DIALOGUE to parse XML. These errors only relate to XML syntax, i.e. they are independend of this project. As such, the following are solutions and descriptions based on our experiences with the errors, but we don't actually know the fine details behind the errors.

### mismatched tag: line _l_, column _c_
This is an XML syntax error informing you that an element's opening tag does not contain the same text as it's closing one. _l_ will tell you the the line of the closing tag, but you have to look for yourself what opening tag is matches. Make sure you close the tag with the same text (and a forward slash), but look closely whether you need to rename an existing one or add one. All elements must be closed properly!

To prevent this error, it is good conduct to always write the closing tag as you write the opening one and use indentation. That way you always know the order of tags. Some text editors support doing this automatically, for example [notepad++](https://notepad-plus-plus.org/).

### no element found: line _l_, column _c_
This is an XML syntax error that occurs when an element is not closed at all, and it didn't mismatch another tag as the closing one (see above). Check your tags, _l_ will tell you the line where the closing tag should have occured.

### not well-formed (invalid token): line _l_, column _c_
This error occurs when an attribute or tag was not properly written. _l_ will tell you the line where it went wrong. 

Note that an opening tag always looks like this: `<tag att1="val1" att2="val2">`. Spaces are allowed around the equals signs, and anywhere you a space you can use multiple, but no space is allowed between the opening angled bracket and the tag, at least one space needs to go between the tag and the first attribute and between attributes. Quotations marks are mandatory around the values of attributes.

## Other known issues

### Using selectors in an option doesn't work
Using a selector (@p/@r/@a etc.) in a selector produces just the plain text rather than evaluating in-game to some entity. This was built-in as Minecraft currently has a predefined clickEvent on selectors, namely `/msg entity`. This clickEvent can not be overwritten, and thus would result in a part of the option not being clickable, at least not with the desired result. This issue is [known with Mojang](https://bugs.mojang.com/browse/MC-55493?page=com.atlassian.jira.plugin.system.issuetabpanels%3Aall-tabpanel), and if/when it is resolved there selectors in options will be enabled in Project Dialogue.