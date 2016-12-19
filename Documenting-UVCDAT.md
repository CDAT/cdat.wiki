Contents
========
* [Intro](#intro)
* [Setup](#setup)
* [Using RST](#using-rst)
* [Docstring Formatting](#docstring-formatting)
* [Doctests](#doctests)
* [NumPy/Google formatting](#numpy-or-google-docstrings)

Intro
-----
In UVCDAT, we use Sphinx to document our python code.
Sphinx is a utility that lets you take documentation in your source code and generate references in a
number of different formats (webpage, PDF, unix man pages, etc.).

__Note:__ This wiki is intended for developers, so I will assume the reader has knowledge of how to set up a conda
environment for whatever part of UVCDAT that they are working with.

Setup
-----
After getting your uvcdat conda environment set up, ```$ conda install sphinx``` with that environment activated.
If there isn't some sort of [documentation directory](https://github.com/UV-CDAT/vcs/tree/master/docs) at the root
of your project, go ahead and make one. Inside of the documentation directory, run ```$ sphinx-quickstart```. This will
take you through the sphinx setup process, and generate a [conf.py](https://github.com/UV-CDAT/vcs/blob/master/docs/conf.py)
and [Makefile](https://github.com/UV-CDAT/vcs/blob/master/docs/Makefile) which will be used by Sphinx to generate
various formats of output for your documentation.

Using RST
---------
By default, Sphinx uses reStructuredText formatting to interpret the appropriate format for your documentation output.
There are many built-in directives to help with the documentation process. I will discuss some of these that are
used frequently in VCS, and what their final (webpage) output looks like.

#### :param:, :type:, :return:, :rtype: ####
These directives are used to document a function's parameters, returns, and their types:

__docstring example:__
```python
"""   
    :param projection: Specify a geographic projection used to convert x/y
        from spherical coordinates into 2D coordinates.
    :type projection: :py:class:`str` or :py:class:`vcs.projection.Proj`
    
    :returns: A VCS line object
    :rtype: vcs.line.Tl
"""
```

If you include a reference to a class or type particular to your package in the return type or parameter type directives,
when the output is built there should be a link to that documentation in the output.

#### Example ####
Putting _any text_ between two colons (i.e. ```:Words Words:```) indicates that the text should be output in bold, with a colon.
In vcs, this is commonly used to denote a code example:

__docstring example:__
```python
    """
    :Example:
    
        .. doctest:: canvas_boxfill
        
            >>> a=vcs.init()
            >>> a.show('boxfill') # Show all the existing boxfill graphics methods
            *******************Boxfill Names List**********************
            ...
            *******************End Boxfill Names List**********************
            >>> box=a.getboxfill('quick') # Create instance of 'quick'
    """
```

#### Note ####
The note directive is for any kind for side notes that you wish to make about the thing you are documenting.
In VCS it is commonly used to note important tips on using the functions provided in the module:

__docstring example:__
```python
    """
    .. note::
    
        ffmpeg ALWAYS overwrites the output file
    """
```
For the note to display properly, there must be a blank line between the ```.. note::``` declaration and its contents,
and its contents must be contained within an indented block, as pictured above.

#### Admonitions ####
Admonitions allow you to make a note-like directive with any text you want as the header.
In VCS, this directive is used for a number of reasons. One of them is to indicate that a function has not been implemented:

__docstring example:__
 ```python
    """
     .. admonition:: Audio configuration
    
        via the options arg you can add audio file to your movie (see ffmpeg help)
    """
 ```
 
Admonitions require a block of indented text for the body, just like the note directive. The header text will be rendered
as whatever text you have following the '::', i.e. ```.. admonition:: Hello``` will have __Hello__ as the header text.

#### References to Python objects/classes/functions ####
To refer to a Python object/class/function inside of the package you are documenting, simply put
```:py:(class|obj|func):`module.file.name` ``` wherever you wish to link to the relevant source.

__docstring example:__
```python
    """
    :py:class:`vcs.line.Tl`
    """
```
This would create a link to the Tl class in VCS's line module.


If you use the [intersphinx](http://www.sphinx-doc.org/en/stable/ext/intersphinx.html) extenstion, you can link to the
documentation of external modules (i.e. ```:py:class:`numpy.ma.MaskedArray` ``` would provide a link to NumPy's 
MaskedArray class documentation).
Even if you don't use intersphinx, the RST directive for referring to documentation internal to your module is the same.

#### More RST stuff ####
Sphinx has a lot of [custom markup](http://www.sphinx-doc.org/en/stable/markup/index.html), and a solid
[RST Primer](http://www.sphinx-doc.org/en/stable/rest.html) to introduce users to reStructuredText syntax.
These sources contain much more detailed information on the subject than can be offered here.

Docstring Formatting
--------------------
Sphinx cares a great deal about how your documentation strings are formatted. Improper formatting is likely to affect
the final output that Sphinx builds, so it's important to follow these guidelines when writing docstrings:

#### Limit lines to 80 characters ####
Lines over 80 characters are likely to extend past the styling of a webpage or the boundaries of a PDF file.
Limit lines to 80 characters, and the output should look good in any format.

#### Directive spacing/formatting ####
If you use a directive within a docstring, it's important to clearly indicate where that directive ends by leaving a
blank line between it and the rest of the documentation. If it is a directive that has a block of text attached to it
([note](#, [doctest], etc.), make sure you properly un-indent any text below it that should not be included in the directive.

#### Consistent Tabbing ####
If you're bringing documentation in from other sources (i.e. [xmldocs.py]() in vcs), make sure that the tabbing in that
that documentation aligns with the same column as the file where you are importing it. Mismatched tabs can cause bad
formatting in the final output.

#### Docstrings start immediately ####
It's a good practice to start the docstring text on the same line as the beginning of the dosctring, i.e.: 

```python 
    """Start documentation ..."""
``` 

versus 

```python
    """
    Start documentation ...
    """
```

Doctests
--------
In VCS, we put doctests in our docstrings because they allow us to show users simple examples of how to use various
functions/classes, and those examples can be run through the doctest module to tell us whether they will run without errors.

#### doctest format ####

__docstring example:__
```python
    """
    .. doctest:: canvas_getdrawlogo

        >>> a=vcs.init()
        >>> a.getdrawlogo()
        True
        >>> a.drawlogooff()
        >>> a.getdrawlogo()
        False
    """
```
This would create a highlighted block of python code in the html output.

As seen above, the doctest directive can be given a namespace on the first line (e.g. ```.. doctest:: doctest_name```). 
This puts the doctest into the named group of tests, so that when Sphinx runs the tests, 
any test setup or cleanup specific to that group will be run in conjunction with those tests.

Doctests are meant to emulate the feeling of typing script into an interactive Python console, so that is how they are
formatted. The ```>>>``` must precede lines of test code, and if that code should cause something to be output to the
console, the output must go on the line beneath the test code.

[doctest's ELLIPSES](https://docs.python.org/2.7/library/doctest.html#doctest.ELLIPSIS) option allows you to spoof some 
of the expected output by using a ```...```. This option is enabled by default if you are running your doctests via 
Sphinx, but if you need to run the doctests via the command line or in a script, you have to enable the option either
in the doctest itself. See the documentation on doctest [directives](https://docs.python.org/2.7/library/doctest.html#directives)
for more information.


#### doctesting with Sphinx ####
Sphinx has detailed documentation on using the [doctest](http://www.sphinx-doc.org/en/1.5.1/ext/doctest.html) extension.

You can use entries in sphinx's config.py to set up global setup/cleanup code needed for your doctest (for importing 
needed libraries or destroying objects you created in the tests.)

To use the extension (once your config.py is set up correctly), all you have to do is run ```$ make doctest``` in your
documentation directory.

_Make sure that your conda environment is active, that your working version of whatever UVCDAT library you are working
on is installed, and that you have Sphinx installed in your conda environment __before__ you run ```$ make doctest```_

#### doctesting without Sphinx ####
In VCS we found that Sphinx runs all doctests on the same instance of a Python console. While that might be fine for
smaller packages, VCS is large, and we ended up with doctests that had a lot of conflicts when run sequentially on a
single Python instance.

To fix this, we had to write a [script](https://github.com/embrown/vcs/blob/more_more_documentation/docs/doctest_info/scripts/doctest_vcs.py) 
to test individual modules in the package using [doctest.testmod](https://docs.python.org/2.7/library/doctest.html#doctest.testmod).
In VCS we run a [bash script](https://github.com/embrown/vcs/blob/more_more_documentation/docs/doctest_info/scripts/run_all_doctests.sh)
that runs the python script above for each module in the package. It then runs a logging function that parses the doctest 
output to generate a markdown-formatted log file containing all of the errors encountered when running the doctests, 
and all of the locations in the module where there are no doctests. The latter bit of information is very helpful in 
determining where more documentation may be needed in the module.

Running doctests this way means that you don't necessarily have to put them in a Sphinx doctest directive (though doing 
so still gives them nice markup in the output). It also doesn't take into account the namespacing of the doctests.

NumPy or Google Docstrings
--------------------------
If you don't like the idea of typing :param:, :type:, :return:, etc. in all of your documentation, you can use Sphinx's
[Napoleon extension](http://www.sphinx-doc.org/en/1.5.1/ext/napoleon.html) and write your documentation in NumPy or
Google format. These look to be much more legible and easier to write in.

