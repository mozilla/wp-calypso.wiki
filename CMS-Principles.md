# Glossary

- **Static Component** - A component that is read only and non-interactive. (EG: A header or hero block with an image and subtitle)
- **Dynamic Component** - A component that can be manipulated by user interaction. (EG: An embedded Etherpad)
- **Bespoke Page** - A highly customized page crafted entirely outside of the CMS that is only editable by a developer.
- **Hybrid Page** - A page crafted outside of the CMS that contains content drawn from one or more CMS pages. Typically such a page will require one or more designers and developers to create.
- **CMS Page** - A page crafted entirely inside the CMS. Such a page will have very simple markup and any interactivity will be constrained within dynamic components.
- **Template** - A pre-constructed CMS page that can be used as a starting point. Templates are primarily composed of components drawn from the Mozmaker library with some additional CSS for overall styling and component customization.

# Directives

- **Dynamic components in the CMS cannot contain children.** For example: a tab switcher must be created outside of the CMS. Its children would be individual pages in the CMS.
- **Dynamic components may only have 1 property** For example: an Etherpad component has a URL, but no additional properties may be set.
- **Content in the CMS must not require display logic.** CMS pages should be effectively static and expected to either be completely visible or completely hidden.


# What Does this Mean for Me, the User?

* **Editing existing pages:** When pages, or parts of pages, are made with the CMS, you can edit the content (copy, images, links) without needing an engineer or designer to intervene. You can preview your changes, save them, and publish them when you're ready. We'll be migrating a lot of content from our existing web properties (e.g. teach.mozilla.org and mozillascience.org (soon to be moved to science.mozilla.org)) to the CMS, so certain pages will become more easily editable. You'll need to have authoring privileges for that specific domain. [add info about how to identify whether a page is editable or not - will it be because an "edit" button appears, assuming you have privs?]

* **Creating new pages on our existing properties:** You can create new pages on our existing web properties (assuming you have authoring privileges on that domain), but keep the following constraints in mind:

 * If your page has any special dynamic elements (e.g. a form, a Twitter feed, an embedded etherpad, a tabbed structure), you'll need an engineer to help set up your page. To get this in the backlog, file a github ticket or talk to a PM. 

 * If your page has any special design elements (i.e. it doesn't fit into one of our predefined templates, or it can't be built with the basic defined typography and colours), you'll need a designer to help. File a github ticket!

 * If your page *doesn't* have any special elements, you can create and publish a page on one of our existing properties (e.g. teach.mozilla.org or science.mozilla.org). It will automatically include things like the header, footer, Tabzilla, and navigation of the site you're building on. If you need this page added to the main site navigation, please talk to a PM.

 * For certain templates, some of those elements may not appear. As an example, the scrolling guide template will NOT include the Teach site sidebar navigation, even when published to teach.mozilla.org. This is because the scrolling guide template has its own sidebar navigation.



 

