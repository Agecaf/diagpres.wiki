# Identifiers
## What are ids?
Every element of a webpage can have a unique identifier. If there's more than one element with the same identifier, undesired behaviour might occur.

SVG images are different from other types of images in that their internal structure can be made part of the website. Thus the elements of our diagrams are elements of the website, and can be accessed via their identifiers.

Identifiers are made up of letters `a-z`, `A-Z`, numbers `01-9` and underscores `_`. For example the following are valid identifiers: `camelCaseId1`, `snake_case_id_1`, `d1_b_0_2_Z`.

## How are they used?

When you want to apply a filter `myFilter` to an object `objectId` at a particular frame, you add `[myFilter, objectId]` to the list of filters of the frame. 

(See [Filters] for more information on this.)

If you want to apply the filter to several objects, you use `[myFilter, objId1, objId2, objId3]`.

However, it becomes quickly unbearable to have to mention each object if we want to filter many objects; for example if we want to hide every object. This is why we use regex patterns.

# Regex
## What is Regex and how is it used?
Regex stands for regular expressions. They provide patterns which either match or don't match an object's identifier. For example, `/objId[123]/` matches `objId1`, `objId2` and `objId3`; and `//` matches everything.

To use a regex expression in our filters, surround the regex with slashes: `/regex/` (this is to differentiate them from ids), and use it in the filter. 
For example, `[hidden, //]` applied the hidden filter to every object, and `[myFilter, "/objId[123]/"]` is equivalent to `[myFilter, objId1, objId2, objId3]`.

## Basics of Regex

The non-special characters (`a-zA-Z01-9_` included) form parts of patterns which are matched directly.
For example, `/cat/` matches `cat`, `catastrophe`, `a_cat_in_a_box` but not `dog`, `Cat` or `c_a_t`.

You can use square brackets to allow for one of multiple characters. For example, `"/ca[tp]/"` will match `cat`, `cap`, `capital` but not `can`. 

**Note**: When using square brackets `[]` (or curly braces `{}`) inside your regex, remember to surround your regex by apostrophes `"`, since square brackets are special characters in YAML, and it needs the apostrophes to know it's part of a string.

Square brackets can also be used to check for elements in a class. For example `"/[a-zC0]at/"` will match `cat`, `rat`, `0at`, `Cat`, but not `Rat` or `Pat`. Other examples of classes are `[0-9]` and `[A-Z]`.

Square brackets with a caret are used to match anything except the things in the class, for example `"/[^A-Zp]at/"` will match `cat`, `rat` but not `pat` or `Mat`.

Period `.` matches any character, `\d` any digit, `\D` any non-digit, `\w` any word character (letter digit or underscore), `\W` any non-word character. For example `/obj_\d_./` matches `obj_4_2`, `obj_7_X`, but not `obj_0_` or `obj_X_Y`. 

`?` matches 0 or 1 of the previous character, `+` 1 or more, `*` zero or more. For example, `/obj_x?_y+_z?/` matches `obj__y_`, `obj_x_yy_z` and `obj_x_yyyy_zzz` but not `obj_xx_y_z` or `obj_x__z`.

## Example

Suppose you have objects in a grid, and give the ids `d1_i_j_X` where `d1` is unique to the diagram (there could be several diagrams in one page), `i` and `j` are the position in terms of row/column, and `X` is either `Z`, `0`, or `e`, depending on the type of the object.

To hide all objects, you'd use `[hidden, //]`.

To show all objects in the first row, you'd use `[normal, /d1_1/]`.

To show all objects in the second and third rows you'd use `[normal, "/d1_._[23]/"]`.

To show all elements in the first row or first column which are not of type `e`, you'd use `[normal, "/d1_1_._[^e]/", "/d1_._1_[^e]/"]`.

# Choosing the right identifiers

Try to choose identifiers in such a way that objects that are associated in some way (that may require them to appear/disappear at similar moments) have some similarity in their name, that can be recovered with regex.

For example, if you have sequences of arrows, try to have each sequence of arrow have its own "key".

# Setting identifiers

In Inkscape, this can be done by selecting the object, then going into the *Object > Object Properties* menu. Then, change the `ID` field, and click `Set`. If you don't click `Set`, the id will not have been changed.




