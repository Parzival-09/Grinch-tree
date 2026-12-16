Grinch Tree: make it your own
=============================

This is the "Chase's tree" joke page. Instead of leaving a gift under the
tree, visitors donate cuts to chop it down. After 15 cuts, the tree falls.

There are two ways to put your own name on it.


1. Quick way: use a link with your name (nothing to host)

   Add ?name=YourName to the end of the page link. For example:
     https://YOUR-LINK/?name=ShaeLyn

   The page will say "ShaeLyn's tree", and that tree keeps its own cut
   count, separate from Chase's tree and everyone else's.

   You can also scroll to the "Want your own tree?" box on the page, type
   your name, and tap "Get my link". Then copy the link or open it.

   Names can be up to 24 characters. Letters, numbers, spaces, periods,
   apostrophes, and hyphens are kept; other characters are removed.

   Note: the link preview that WhatsApp shows (the little card with the
   title and picture) still says "Chase's tree", because WhatsApp reads
   the preview before the page can change the name. The page itself shows
   your name once it opens. For a preview with your name, host your own
   copy (below).


2. Full way: host your own copy on GitHub Pages

   a. Get the files: index.html and og.png.
   b. Open index.html in a text editor and find this line near the top of
      the script section:
        var DEFAULT_NAME = 'Chase';
      Change Chase to your name, keeping the quotes:
        var DEFAULT_NAME = 'ShaeLyn';
   c. Optional, for the WhatsApp preview: near the top of index.html,
      change "Chase's tree" in the <title> and og:title lines, and
      "Chase's Christmas tree" in the description lines, to your name.
   d. On GitHub, create a new public repository and upload index.html and
      og.png.
   e. In the repository, go to Settings, then Pages. Under "Build and
      deployment", set Source to "Deploy from a branch", pick the main
      branch and the / (root) folder, and save.
   f. After a minute or two, your page is live at
        https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

   Your copy's default tree gets its own cut count, separate from Chase's,
   as long as the default name isn't Chase. Visitors can still use
   ?name=Someone to make other trees on your copy.


Good to know
- The cut counts are stored on a free public counter service, so everyone
  who opens the same tree sees the same count.
- og.png is the preview picture. Keep it next to index.html.
