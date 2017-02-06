# What is a userscript and how to use them?

A userscript is a little JavaScript file that gets injected into a webpage to alter it in various ways. It could remove some annoying ads, automate some functionality or even add new content. Browsers do not have the functionality to inject userscripts into a webpage built-in, but an addon named [Tampermonkey](https://tampermonkey.net/) allows for this.

Tampermonkey is available for many different browsers, including Google Chrome and Firefox. To install Tampermonkey, visit their website, search for it in your browser's store or use one of these links:

* [Google Chrome](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
* [Firefox](https://addons.mozilla.org/de/firefox/addon/tampermonkey/)

[[images/installation/tampermonkey.png]]

A new icon should appear in your browser like in the image above. Once you have installed Tampermonkey, you can install and use userscripts.

# Installing Better Document Importer

To install the Better Document Importer, visit [OpenUserJS](https://openuserjs.org/scripts/NekiCat/Better_Document_Importer) and press the install button.

[[images/installation/openuserjs.png]]

You will be forwarded to a Tampermonkey page where you can inspect the Importer's source code if you wish, or else just press install near the top.

[[images/installation/install.png]]

The userscript is now active on any newly opened page on FiMFiction. If you already have a chapter opened in a tab, please reload the page to activate the script.

# Using the Importer

When you press the import button for the first time, you will be prompted to log in to Google if you aren't already and to allow the Better Document Importer read-only access to your documents. Google will remember if you accept and you will not be asked again.

>Warning: If you see the userscript requesting write access to your Drive, please do not accept! The Better Document Importer will never try to write anything to your drive or your documents. At best, this is a bug, but maybe an attacker is trying to gain access!

After you have allowed the userscript read-only access to your Drive, a window will open where you can browse your Drive directories and documents. The document to import does not have to be public. Click the choose button once you have selected your document and the Better Document Importer will import your document.