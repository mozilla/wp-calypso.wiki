# Glossary

- **Static Component** - A component that is read only and non-interactive. (EG: A header or hero block with an image and subtitle)
- **Dynamic Component** - A component that can be manipulated by user interaction. (EG: An embedded Etherpad)
- **Bespoke Page** - A highly customized page crafted entirely outside of the CMS that is only editable by a developer.
- **Hybrid Page** - A page crafted outside of the CMS that contains content drawn from one or more CMS pages. Typically such a page will require one or more designers and developers to create.
- **CMS Page** - A page crafted entirely inside the CMS. Such a page will have very simple markup and any interactivity will be constrained within dynamic components.
- **Template** - A pre-constructed collection of components that can be used as a starting point for a CMS page. A template is primarily composed of components drawn from the Mozmaker library with additional CSS for page-level styling and component customization.

# Directives

- Dynamic components in the CMS cannot contain children. (EG: A tab switcher must be created outside of the CMS.)
- Markup in the CMS must not require display logic.
- Dynamic components may only have **1** property (EG: An Etherpad component has a URL, but no other properties may be set)