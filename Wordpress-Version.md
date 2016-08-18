This is more for reference than anyone to need to know. The Wordpress editor can use as input the Markdown copied from GitHub -- this requires a Markdown plugin or, as on the [CC Certificates site](https://certificates.creativecommons.org/), enabling the [Markdown module in the JetPack plugin](https://jetpack.com/support/markdown/).

You must be using the Text mode in the Wordpress editor (tab in top right of editor).

For a module, everything in the Markdown except the title should be pasted after the first two shortcodes (these provide the top and sidebar navigation)- content should be put following:

   `[pagelist child_of="58386" depth="1" class="topnav"]`

   `[modnav title="Core Certification" type="module"]`

Markdown goes into Wordpress...

![Markdown in Wordpress](https://github.com/creativecommons/cc-cert-map/blob/master/img/markdown%20in%20WP.jpg)

and when published looks like:

![Markdown published in Wordpress](https://github.com/creativecommons/cc-cert-map/blob/master/img/rendered%20in%20wp.jpg)

Note that images may require an upload to Wordpress if the plan is to keep them local, for now, we can reference URLs in GitHub for images.

Also, and links to .md files will need a manual update- these typically are going to be on the main certificate page that has an index. The sidebar links are generated in Wordpress by the parent-child-sibling relationship of Wordpress pages.



