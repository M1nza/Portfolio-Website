# Minza Sadiq · Static Portfolio

A multi-page HTML and CSS portfolio that presents projects, technical skills, education and contact information. Bootstrap 4 supplies the responsive grid and navigation, with page-specific styles for the visual treatment.

| Page | Content |
| --- | --- |
| [index.html](index.html) | Introduction and main navigation |
| [Project.html](Project.html) | Project cards and work samples |
| [skill.html](skill.html) | Technical skills |
| [Education.html](Education.html) | Education and certifications |
| [contact.html](contact.html) | Contact layout and form interface |

## Preview locally

Open [index.html](index.html) in a browser, or serve the repository root with Python and visit `http://localhost:8000/`.

```sh
python -m http.server 8000
```

Browser access to the configured CDNs is needed for Bootstrap, its JavaScript dependencies, icons and fonts. Some image and contact references are placeholders or refer to files outside the checkout.

## Hosting

This source has no build step. A GitHub Pages deployment would serve `index.html` and the linked static files from its publishing root. Look for the current React and TypeScript portfolio in [M1nza/website](https://github.com/M1nza/website).
