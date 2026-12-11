WizeLabs Health - home website (hub for all eight WizeLabs tools)
A not-for-profit initiative. Created and compiled by Dr Surendran Venkataraman and Dr Angusubalakshmi Rajasivachalam. (c) 2026.

The full illustrated guide is the Claude doc "WizeLabs Health hub: setup and visibility guide".

QUICK STEPS
1. On GitHub, create a new PUBLIC repository named exactly:  docsuren.github.io
2. Upload EVERY file in this folder to the top level of that repository (not inside a sub-folder):
     index.html  404.html  robots.txt  sitemap.xml  social-preview.png
     favicon-48.png  apple-touch-icon.png  .nojekyll  README.txt
   (.nojekyll is hidden on some computers. If it does not upload, create it on GitHub:
    Add file > Create new file > name it .nojekyll > leave it empty > Commit.)
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main, / (root) > Save.
4. Wait a few minutes, then open https://docsuren.github.io/

The eight tool repositories (samplewize, quizwize, statwize, qualwize, phc-essentials, nutriwize,
oscewize, financewize) are not touched. They keep working at their current addresses.

WHY THIS REPOSITORY MATTERS FOR VISIBILITY
robots.txt and sitemap.xml in this repository are the only ones search engines read for the whole
of docsuren.github.io, so they cover the hub and all eight tools.

AFTER IT IS LIVE
- Add the site to Google Search Console as a URL-prefix property: https://docsuren.github.io/
  Verify with the HTML file Google gives you (upload it here, next to index.html, unchanged).
  Then submit the sitemap: sitemap.xml
- Import the site into Bing Webmaster Tools from Google Search Console.
- Add a "WizeLabs Health home" link to each tool (see the guide, Step 4).

UPDATING
index.html: the tool list, task list, resource links and calendar are plain lists near the end of
the file (const T, K, R, L and O). The tool cards are also written out in the HTML for search
engines; ask Claude to rebuild the file after changing the lists, so both copies match.
After a real change, update the <lastmod> date for that page in sitemap.xml.
