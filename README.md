# Responsive HTML Table

A small front-end learning project that demonstrates how to structure tabular information with semantic HTML and present it with responsive CSS.

## Project overview

The page displays a sample directory with four columns: name, programme, fee, and age. The content is static demonstration data; it is not connected to a real organisation or database.

## Features

- Semantic table markup with a caption
- Column headings using table header cells and `scope="col"`
- Readable spacing, typography, and row hover feedback
- Horizontal scrolling for narrow screens
- Responsive page spacing and table layout

## Technologies

- HTML5
- CSS3

## Run locally

1. Clone or download this repository.
2. Keep `table.html` and `styles.css` in the same folder.
3. Open `table.html` in a modern browser.

No dependencies, package manager, or build tools are required.

## Project structure

```text
table-layout/
├── table.html   # Semantic table structure and sample rows
├── styles.css   # Page and responsive table styling
├── README.md
└── LICENSE
```

## What this project demonstrates

- **Table structure:** `table`, `caption`, `thead`, `tbody`, `tr`, `th`, and `td` have distinct roles.
- **Accessible headings:** `scope="col"` identifies each column heading for assistive technology.
- **Responsive overflow:** a wrapper with horizontal scrolling keeps the table usable on small screens without forcing the entire page wider.
- **CSS presentation:** spacing, borders, typography, and hover states make the data easier to scan.

## Limitations

This is a static HTML/CSS exercise. It does not provide real employee records, sorting, filtering, editing, authentication, or database storage. The sample names and values are illustrative only.

## Future improvements

- Add JavaScript sorting and filtering.
- Add pagination for larger datasets.
- Load records from a documented API.
- Add automated accessibility and browser tests.
- Replace sample content with clearly labelled fictional test data if the project is expanded.

---

Created by **Nazir Ahmed** as part of my front-end development learning journey.
