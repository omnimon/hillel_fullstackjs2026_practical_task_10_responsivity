# Simple Site — SCSS Refactor

This project is a refactored version of the **Simple Site** template migrated from plain CSS (with media queries) to **SCSS**.

## What has been actually refactored:

- CSS was converted to SCSS (to the most possible extent)
- Styles were split into separate SCSS components
- SCSS variables were used instead of CSS variables
- Nested selectors were applied where appropriate
- Mixins were added for reusable styles (as stated in the hillel task)
- Media query mixins were used for responsive design (tried to keep it intact..but we'll see)

## Project Structure

```
scss/
├── abstracts/
├── base/
├── layout/
├── sections/
└── main.scss

css/
└── style.css
```

## Build CSS

SCSS is compiled into regular CSS.
The generated `css/style.css` file is included in the repository.

I've added a script to rebuild CSS manually easier (even though it's being watched as well):

```bash
sass scss/main.scss css/style.css
```
