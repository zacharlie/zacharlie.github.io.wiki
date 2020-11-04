Welcome to the zacharlie.github.io wiki!

Why a wiki for a GitHub pages site? Well, mostly because I have control over it, and I like to double check the exact behaviour of GitHub functionality before implementing things on someone else's production site.

For example, do [[MediaWiki links|mediawiki]] work OOTB with the default markdown? And what about [relative](relative-link) or [nested](relative-link/nested-page) links? What if you add [strange characters](strange>characters) to the URL path? Does GitHub automatically encode it for you? These are the things that are either undocumented or buried, so it makes a lot more sense to run our own tests. Otherwise, you just won't know what you don't know.

![Test Image](./media/9C8CCC3CF58195393455ED6AEC8217C1FAB189E9B62C3576881E6A0286E8A233.png)

I can now say with certainty that the links that show up in "preview" mode are not the same addresses that are created when published. Many a gotcha to discover.