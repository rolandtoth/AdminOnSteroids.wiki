# AddNewChildFirst

*Add new page as first child instead last*

A new page will be added as a first sibling if its template matches the template enabled in this submodule. Unlike setting the sorting on the parent page this tweak enables manual sorting afterwards. Idea is based on horst's [PageTree Add New Child Reverse](https://processwire.com/talk/topic/4758-pagetree-add-new-child-reverse-on-top/) module and re-thought by abdus/adrian using $pages->sort() available from ProcessWire 3.046.