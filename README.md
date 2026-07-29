# Dashboard (Step by step learn Html + Css best practices)

[LINK: https://dylut2000.github.io/build-a-dashboard-html-css](https://dylut2000.github.io/build-a-dashboard-html-css/)

Build Dashboard using Html and Css only

![alt text](./img/dashboard-1.png)

![alt text](./img/dashboard-2.png)

by:

[Dylut2000 Twitter](https://twitter.com/dylut2000)

[Dylut2000 Github](https://github.com/dylut2000)

## HTML structure

This project uses semantic HTML to make the document more accessible and easier to understand:

- `aside` (left): The sidebar containing branding and the main navigation.
- `header`: The fixed top header with search and action icons.
- `main`: The primary content area containing an overview, key metric cards, and recent activity.
- `section` / `article`: Used to group related content (cards and activity lists).
- `nav`: The primary navigation inside the sidebar.

The CSS variables are extracted to `variables.css` and imported into `style.css`. `style.css` is ignored in `.gitignore`, while `variables.css` is kept under version control.
