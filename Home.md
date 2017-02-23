Welcome to the UpdateESIPwiki wiki!

This repository is used to update already existing pages on the ESIP Wiki that constitute the majority of links on these pages:

http://wiki.esipfed.org/index.php/Concepts_Glossary (as well as the dialect specific instances of the glossary)
http://wiki.esipfed.org/index.php/Documentation_Recommendations

New recommendations need to have pages created for them with <div> id that match up with the cw:spiral/cw:code for each recommendation profile in the recommendation. The page name needs to match the cw:tag. 

New dialects need glossary pages with corresponding div/ cw:dialect/cw:code.

The text files need to be written and the ESIP wiki pages need to be created before the python script is employed. The best way to use this repository is to simply add lines to the batch scripts for the respective page type.

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/writeAllDialectsGlossaries.sh

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/writeWikiSpiralTableFiles.sh

Once the files have been written and the ESIP Wiki page is created, the update batch scripts need to be added to.

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/updateWikiGlossary.sh

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/updateWikiRecSpiral.sh

The whole process including the full glossary is then run by executing the script:

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/wikiRecUpdater.sh

To peek under the hood:

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/writeWikiSpiral.sh

https://github.com/scgordon/UpdateESIPwiki/blob/initialIngest/writeWikiGlossary.sh

