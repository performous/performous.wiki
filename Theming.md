Themes are a way to change the look of Performous without touching the code.
They are located in the data dir under `themes/` and can be changed through the
configuration menu.

## Making your own theme

To get started, just make a new folder under themes and start modifying files
found in the default theme. Performous will always revert back to default theme
if it doesn't find some file in a custom theme, so you don't need to copy files
that you are not modifying.

*Note:* The screen layouts in Performous might change in the future, so you
should be prepared to maintain your theme...

## Important Paths

### Linux

On Linux Performous will utilize paths conforming to the [XDG Base Directory
Specification][]. This means that Performous will utilize the following list of
environment variables to populate the relevant paths for *user specific* data
**in addition** to the system wide search paths.

In the event that the corresponding variables are **not** set, the default
locations indicated in the [XDG Base Directory Specification][] will be used.

| Performous Component    | XDG Environment Variable | XDG Default Value                       |
|-------------------------|--------------------------|-----------------------------------------|
| Configuration Directory | `XDG_CONFIG_HOME`        | `${HOME}/.config/performous`            |
| Data Directory          | `XDG_DATA_HOME`          | `${HOME}/.local/share/games/performous` |
| Cache Directory         | `XDG_CACHE_HOME`         | `${HOME}/.cache/performous`             |

Finally in addition to `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, and `XDG_CACHE_HOME`
a user specific search path can be constructed with the respective variables
`XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`, and `XDG_CACHE_DIRS`.

When doing development of a new theme one can set their own location with an
environment variable or use the default *user* location for themes (e.g.
`${HOME}/.local/share/games/performous/themes`).

### Tools and formats

Most of the images are in [SVG][] vector format. This allows resolution
independency as vector images can be scaled without loss of quality. In theory,
SVGs can be edited with a regular text editor as they are [XML][], but you'll
probably want to use a specialized drawing program, such as [Inkscape][], which
is free.

For dynamically modified text (e.g. song lyrics) text style (font, fill and
outline colors and position) are loaded from SVG. Performous may override SVG
positioning for elements that are animated or that are aligned to screen
borders to accommodate for different aspect ratios.

You should verify that your theme works properly in very tall and very wide
displays, over the range of aspect ratios supported by Perf

3d objects are in the simple [Wavefront Obj][] format, which almost any 3d
modelling program can export. Just be careful with alignment and normals so
that your object appears the right way (especially Blender has been found to
mess up things easily). Only the most basic features are supported.

### Notes

-   We ship all the fonts that we use together with Performous.  Currently it
	is not possible to include fonts with themes.
-   You cannot use `text-anchor:middle` in `tspan` as a bug in the SVG
	rendering library, *librsvg*, causes a segfault/crash on Windows.
	(Tronic's note in 2013: is this still relevant to current versions?)
-   Changing themes currently requires restarting Performous.  
-   In the default theme the document size for `intro_*.svg` files (e.g.
	`intro_bg.svg`, `intro_configure.svg`, etc) is 1000px x 800px.
-   SVG images in the default theme were created with an old version of
	Inkscape.  When opening these images in Inkscape version 0.92 or above users
	may encounter the following dialog window.  Testing of updated images
	utilizing 96 dots per inch (as opposed to the previously used 90 dots per
	inch) does not seem to affect presentation of themes.  It's assumed that
	this is a safe operation.  For more information on this, consult the section
	of the Inkscape FAQ "[DPI change in Inkscape 0.92][inkscape-dpi-change]".

![inkscape-update-dialog](https://user-images.githubusercontent.com/57542/105615738-ad09c980-5d87-11eb-9d10-da730a0d1cc9.png)

## Quick Start

### About 

In this guide we will walk through the process of modifying the default theme
on a Linux host.  These steps will include setup of a location on the local
filesystem to hold the theme, placing the theme under source control, and
making modifications to the existing "default" theme. 

The modifications will be kept to some simple changing of the background image,
updating some layers for menus, and finally debugging of issues discovered.  

The examples below assume the use of the Bourne Again Shell (aka "BASH").  Users
who have chosen to use a different shell (e.g. `tcsh`, `zsh`, `ksh`, etc) may
need to make appropriate changes for their shell.

### Getting the source-code

Performous ships with a "default" theme.  The location of where this is stored
is largely a mechanism of how Performous is installed.  As this can vary (and
may not represent the most up to date version of the default theme) we will
download a zip bundle of the source-code and extract the default theme.

- 	Start by creating a temporary directory in which to store our unpacked
	source-code.  
- 	After creating this temporary directory, download the
	[source-code][performous-source] and unpack it in our temporary directory.
-   Note the full path to the `data/themes/default` directory containing our
	default theme for use in subsequent commands.

Copy/paste setup snippet below (note one doesn't need :

```bash
PERFORMOUS_TEMP_DIR=$(mktemp -d)
cd "${PERFORMOUS_TEMP_DIR}"
curl -L -o performous-source.zip https://github.com/performous/performous/archive/master.zip
unzip performous-source.zip
PERFORMOUS_DEFAULT_THEME="${PERFORMOUS_TEMP_DIR}/performous-master/data/themes/default"
```

After running that code snippet we have an environment variable
`PERFORMOUS_DEFAULT_THEME` which can be used to reference the location of the
default theme.  Users who chose **not** to use the above snippet will need to
set the location by hand, or make relevant changes in later commands.

### Directory Setup

Next we will create a new directory to hold our theme.  In most situations
Linux users may use the default location under `$XDG_DATA_HOME` (i.e.
`${HOME}/.local/share/games/performous/themes`).  

To begin, we're going to introspect where Performous expects our themes to be
located.  As mentioned in the guide above, Performous conforms to the 
FreeDesktop.org [XDG Base Directory Specification][].  This means we can begin
by checking for the presence of the `XDG_DATA_HOME` environment variable.

```bash
echo $XDG_DATA_HOME
```

If a blank line was returned, then no value is currently set.  This means that
Performous will look for themes in the directory
`${HOME}/.local/share/games/performous/themes`.  If a value _was_ returned by
the `echo` command (.e.g. `~/applications`) then the path Performous will search
for themes may be referenced as `$XDG_DATA_HOME/performous/themes`.  Make a note
of the path where themes will be stored so that we can prepare the directories.

If `$XDG_DATA_HOME` was unset run [the following command][explain-mkdir]:

```bash
mkdir -p "${HOME}/.local/share/games/performous/themes"
PERFORMOUS_THEME_DIR="${HOME}/.local/share/games/performous/themes"
```

Next, we will make a copy of the "default" theme into our themes directory.
We're going to name our theme `quickstart-theme` to differentiate it from the
default theme.  [Copy][explain-copy-theme] the location
`$PERFORMOUS_DEFAULT_THEME`  into `$PERFORMOUS_THEME_DIR`.

```bash 
cp -rv "$PERFORMOUS_DEFAULT_THEME" "$PERFORMOUS_THEME_DIR/quickstart-theme"
```

That's it!  Congratulations, you've successfully created a copy of the "default"
theme named "quickstart-theme".  You're ready for the next steps!

### Setup of source control (optional)

As the majority of the files within a theme are text based SVG files, they are
quite conducive to being tracked within `git`.  As you make changes, inevitibly
you will want to remember what was done in the past, revert a mistake, etc.

A full tutorial of how to use `git` is beyond the scope of this quickstart, but
we will cover some of the basics to make things go smoothly.

To start, let's do the following:
  - Initialize our theme directory as a git repository 
  - Commit the initial state (**NOTE**: If you have not setup `git` on your
	system already, you will be prompted to configure your name and email
	address before the commit will succeed).

#### Initialize our theme directory as a source repository

```bash
cd "$PERFORMOUS_THEME_DIR/quickstart-theme"
git init
git add * 
git commit -m "initial repository comit"
```

To check that all of your files were committed correctly, run the following
command:

```bash
git log --summary
```

You should see output similar to the following:

```bash
commit 9207d581d9df7dfc163c5a0b4f88afac745884ca (HEAD -> master)
Author: Brian 'redbeard' Harrington <redbeard@dead-city.org>
Date:   Sat Jan 23 16:25:20 2021 -0800

    initial repository comit

 create mode 100644 arrow_button_down.svg
 create mode 100644 arrow_button_left.svg
 create mode 100644 arrow_button_right.svg
 create mode 100644 arrow_button_up.svg
 ...
```


### Making modifications to the quickstart-theme

In our quickstart theme we're going to make a change to the
`intro_configure.svg` layer used in the main menu of Performous.  We will
replace the glyph of a wrench with the "settings" icon from the [Material]
design system (sometimes called "Material design").  

Resources distributed as a part of Material are dual licensed under [Apache
License 2.0] ("Apache-2.0") as well as [Creative Commons Attribution 4.0
International] ("CC-BY-4.0").  Fortunately, as Performous is
[licensed][performous-license] under the [GNU General Public License v2.0 or
Later][gplv2-later] either of these licenses are compatible for inclusion of
content into Performous.

#### Download the "settings" icon 

Browse the [Material icons resources][material-icons], and download the SVG file
for [settings].

The icon is labeled "settings" and should look like a "cog" or "gear".

#### Open our layer to edited

Using [Inkscape], we're going to open `intro_configure.svg` located in our
"quickstart-theme".  This file should be located in the root of the repository.

After opening the file we should see the following:

![inkscape-intro_configure](https://user-images.githubusercontent.com/57542/105623028-3ee6f600-5dcb-11eb-905a-49f02ad2731e.png)

In a second window, open our settings SVG file:

![inkscape-settings](https://user-images.githubusercontent.com/57542/105623031-427a7d00-5dcb-11eb-8fe3-e3c5132c5cb5.png)

#### Ungrouping the "settings" glyph

SVG files can utilize object ["Grouping"][ibg-grouping] to make it easier to
manipulate multiple objects as if they were a single entity.  Often (as is the
case with our settings glyph) there will be layers for the *background* as well
as the remaining items in the image.

We continue by selecting the settings glyph and then clicking "Object" on the
menu bar.  From the menu choose "Ungroup"

![inkscape-ungroup](https://user-images.githubusercontent.com/57542/105623032-45756d80-5dcb-11eb-8a1d-d0a89592a2bb.png)

After this is done a smaller dashed line should appear outlining our settings
glyph.  This shows that we can now select a single *object* within our SVG file.

#### Merging the contents

Now, we are going to click on the wrench glyph in the `intro_configure.svg`
window and note the placement and size of the glyph.  The X/Y position as well
as the width and height of the selected object can be noted via the menu bar:

![inkscape-xy-coords](https://user-images.githubusercontent.com/57542/105623035-4908f480-5dcb-11eb-8846-cb2ab1098313.png)

If you do not see these objects on the "tool options" section of the menu bar,
try maximizing the Inkscape window or consulting the [Inkscape interface
documentation][ibg-interface].

As of [57ad2fc], these are the following values for the object location:

| Key        | Value    |
|------------|----------|
| X Position | 651.756  |
| Y Position | 179.718  |
| Width      | 237.182  |
| Height     | 447.031  |

Now, we're going to delete the wrench.  Select it with the cursor and hit
"delete" on the keyboard.  At this stage we have two "bugs" we will need to
remedy.  The first may be obvious: the "shadow" of the wrench glyph.  The second
we will discover as we proceed.

Next, switch to the window with our Material "settings" icon.  Select the glyph
object followed by "copy" from the menu bar under the "Edit" heading.

Now, switch back to `intro_configure.svg` and paste the glyph into the document.

![inkscape-glyph-paste](https://user-images.githubusercontent.com/57542/105623009-21b22780-5dcb-11eb-99a6-cf1d6629bd88.png)

#### Resizing the glyph

Obviously, the glyph is far too small.  We'll need to resize it.  Let's start by
moving the glyph into the same X / Y location that the wrench began in.  One can
use the [selector tool][ibg-selector] with the mouse or use the tool options bar
(which we used to note the X position, Y position, width, and height).  

![inkscape-glyph-resize](https://user-images.githubusercontent.com/57542/105623013-25de4500-5dcb-11eb-8f28-5ebcc879a96d.png)

Next, we want to replace the shadow of the previous glyph.  Select the shadow
and note it's width and height.  Next copy and paste the "settings" glyph.  

#### Aligning the shadow

Click the on the shadow to select that object.  Next hold "shift" and click on
the copied glyph icon (both objects should be selected at the same time). Then
click "Object" on the menu bar and then ["Align and Distribute..."][ibg-align].

A new tab will open presenting a number of options for aligning objects:

![inkscape-glyph-align](https://user-images.githubusercontent.com/57542/105622997-0f37ee00-5dcb-11eb-9d15-44a9977c608a.png)

In this window we first want to change the option for how objects are referenced
relative to each other.  In the "Relative to:" dropdown menu select "First
selected" (you *did* select the shadow and **then** the copied "settings" glyph,
correct ;) ).

Click the "align right sides" button.  The copied settings glyph should snap
into alignment with the right side of the existing shadow.

Click the "align bottom edges" button.  The copied settings glyph should now
snap into alignment with the bottom of the existing shadow.

At this point, we are finished with the original shadow and can delete it.

#### Create perspective on the shadow

Click on the glyph for our new shadow. Then click "Object" on the menu bar and
then "Transform...".
 
![inkscape-glyph-transform](https://user-images.githubusercontent.com/57542/105623015-2b3b8f80-5dcb-11eb-89af-7650d45a2535.png)

In the dialog window enter the value "60.000" into the "Horizontal" field, and
then press "enter" on the keyboard to execute the transformation.

At this point, the glyph should be stretched similar to our the previous shadow.

#### Create a color gradient / fade

Now, our shadow is the right size and propotion.  The final step is to create a
color gradient giving the effect that the shadow is fading away.  

Click "Object" on the menu bar followed by ["Fill and Stroke"][ibg-fill].

Next click on the shadow glyph.  The right click on the value for "40% Gray" on
the color bar at the bottom of the screen, then select "set fill."

![inkscape-gray-shadow](https://user-images.githubusercontent.com/57542/105623025-3bec0580-5dcb-11eb-9d3d-5c5737c45038.png)

Then click on the "Linear gradient" icon, under the "Fill" tab.  This is where
things become a bit more "art" and less "science".  The Linear gradient tool
will present a number of "handles" with which the aspects of the gradient can be
adjusted.  Using these handles, adjust the gradient to your liking.  Note: in
the authors case, the "start" and "end" handles were reversed from their desired
locations.  Clicking and dragging them into their respective spots.
	
![inkscape-gray-gradient-complete](https://user-images.githubusercontent.com/57542/105623023-37275180-5dcb-11eb-907d-ca27846194a7.png)

At this point, our basic edits are complete.  Save the file and we're ready to
see it in use!


### Loading our theme

From here we need to start Performous and change the theme in the configuration.

Once Performous has started, select "Configure", then "Game", and scroll down
until "Theme" is selected.

Once you've selected your new theme *make sure to hit CTRL + S to save*,
otherwise your configuration changes won't be committed.

Now, restart Performous and we can see our changes in effect.

After Performous has started, scroll down in the list to "Configuration".  Our
new background can be seen:

![inkscape-glyph-bug1](https://user-images.githubusercontent.com/57542/105623004-19f28300-5dcb-11eb-8eb8-f80c3de06eb3.png)

Well that's awkward!  That second "bug" mentioned (the first being the old
shadow being left behind, which we fixed) is the background from the original
wrench.

When we go back to Inkscape, we can find the outline of our culprit by scanning
over the document with the "Node" tool.  Here is an example:

![inkscape-glyph-bug2](https://user-images.githubusercontent.com/57542/105623005-1d860a00-5dcb-11eb-9bc9-1adf9eb881e4.png)

We need to delete the existing drop shadow and create one for our new theme.
That said, you've reached the end of this tutorial!

Imagine an all new theme using a neat [inner drop shadow][dropshadow] effect
featured in the "[Inkscape Beginner Tutorials][tutorials]".  Make a whole new
set of backgrounds for your next Karaoke night.  The flexibility is yours!

There are a number of great resources for learning more about [Inkscape].  Check
out the following:

-	[Inkscape User Forums][forums]
-	[Inkscape Beginner Tutorials][tutorials]
- 	[Inkscape: Guide to a Vector Drawing Program][igtavdp]
- 	[Guida ad un Programma di Grafica Vettoriale][igtavdp-it]
-	[Inkscape documentation][]
-	[Roy Torley's Inkscape Tutorial][roytorley]


[XDG Base Directory Specification]: https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html
[SVG]: http://en.wikipedia.org/wiki/Scalable_Vector_Graphics
[XML]: http://en.wikipedia.org/wiki/XML
[Inkscape]: http://www.inkscape.org/
[Wavefront Obj]: https://en.wikipedia.org/wiki/Wavefront_.obj_file
[inkscape-dpi-change]: https://inkscape.org/learn/faq/#dpi_change
[explain-mkdir]: https://explainshell.com/explain?cmd=mkdir+-p+%24%7BHOME%7D%2F.local%2Fshare%2Fgames%2Fperformous%2Fthemes
[performous-source]: https://github.com/performous/performous/archive/master.zip
[explain-copy-theme]: https://explainshell.com/explain?cmd=cp+-rv+%22%24PERFORMOUS_DEFAULT_THEME%22+%22%24PERFORMOUS_THEME_DIR%2Fquickstart-theme%22
[Material]: https://material.io/
[Apache License 2.0]: https://spdx.org/licenses/Apache-2.0.html
[Creative Commons Attribution 4.0 International]: https://spdx.org/licenses/CC-BY-4.0.html
[performous-license]: https://github.com/performous/performous/blob/master/licence.txt
[gplv2-later]: https://spdx.org/licenses/GPL-2.0-or-later.html
[material-icons]: https://material.io/resources/icons/?search=settings&icon=settings&style=baseline
[settings]: https://fonts.gstatic.com/s/i/materialicons/settings/v7/24px.svg?download=true
[Inkscape documentation]: https://inkscape-manuals.readthedocs.io/en/latest/index.html
[ibg-interface]: https://inkscape-manuals.readthedocs.io/en/latest/interface.html
[ibg-selector]: https://inkscape-manuals.readthedocs.io/en/latest/selector-tool.html?highlight=size#the-selector-tool
[ibg-align]: https://inkscape-manuals.readthedocs.io/en/latest/align-and-distribute.html
[ibg-fill]: https://inkscape-manuals.readthedocs.io/en/latest/fill-and-stroke-dialog.html
[ibg-grouping]: https://inkscape-manuals.readthedocs.io/en/latest/grouping.html
[forums]: https://inkscape.org/forums/
[tutorials]: https://inkscape.org/gallery/=tutorial/inkscape-beginner-tutorials/
[dropshadow]: https://inkscape.org/~logosbynick/%E2%98%85inner-shadow-effect
[igtavdp]: http://tavmjong.free.fr/INKSCAPE/MANUAL/html/
[igtavdp-it]: http://tavmjong.free.fr/INKSCAPE/MANUAL_v14/html_it/index.html
[roytorley]: https://roy-torley.github.io/Inkscape_Tutorial/Inkscape_Tutorial_Contents.html
[57ad2fc]: https://github.com/performous/performous/tree/57ad2fc71f625a432f5e82b15bcf44081a29e8f8

# Other online resources
* https://maketext.io/