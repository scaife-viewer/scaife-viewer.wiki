Work on this epic is partly being funded by Brill and by the Mellon Foundation.

The main reading page in Scaife currently consists of a *content_body* and collapsible *sidebars* on the left and right, each of which contains various widgets. The *content_body* itself consists of a *passage-heading*, a *version-selection* (if there are multiple versions), and an *overall* div that contains the *pg-left* and *pg-right* pagination regions as well as the main text rendering—either a single text or a *left* and *right* for display of side-by-side versions that are pagination in sync.

However we want to support (in various phases):

* top-bottom display of parallel texts as well as left-right
* simultaneous display of texts from multiple works (e.g. a text and a commentary; or a text and a lexicon)
* ability to toggle on and off pagination synchronisation when looking at versions of the same work 
* support for widgets in the main *content_body*, especially for larger content such as syntax trees and images
* user control of what widgets are shown (perhaps with multiple widget configurable "widget sets")

We want to look at all of this holistically and build a more flexible pane and widget management system.

This page is the beginning of a design discussion about this new "skeleton" system.

---

It seems like there are three main types of widgets:

* Content Widgets - the main (or secondary) focus of the reader.  they contain the actual text and may have some controls baked in like the pagination controls.
* Configuration Widgets - text size, highlight mode, search, etc.  these widgets are all managing various settings/configuration (provides output rather than takes input)
* Metadata Widgets - provides secondary information (takes input rather than provides output; though could be bi-directional), e.g. morphology of the selected word in the text in a Content Widget

But maybe I'm describing types of components and the panes that contain these widgets only have properties like size/location/open/closed and what widget they contain.

---

Terminology:

* **Widget** - the component that gets put into a Placeholder
* **Placeholder** - can be assigned Widgets
* **Layout** - defines an arrangement of Placeholders

```
Skeleton
	Grid (change dimensions) (duplicates of content type allowed)
		Placeholder+
			WidgetWrapper?
 				Functionality/ContentType
	Sidebar{2} (change widget list)  (no duplicates of content type)
		WidgetWrapper*
			Extra chrome for sidebar widget
			Functionality/ContentType
```