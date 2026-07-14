# Minimal Bio / Resume / Blog

A two-version static personal website:

- index.html is the polished HTML + CSS version.
- plain.html is the same semantic document with no stylesheet.
- styles.css contains the entire visual system.

There is no JavaScript, framework, build step, external font, or package
dependency.

## Personalize the starter

Search both HTML files for the following placeholders and replace them with
your own information:

- Your Name and YN
- Your City
- hello@example.com
- yourusername
- the sample experience, project, and writing content

Keep the body content in index.html and plain.html aligned so the comparison
continues to show presentation rather than different information.

## Preview locally

From this folder, start a small local web server:

    python -m http.server 8000

Then visit:

    http://localhost:8000/
    http://localhost:8000/plain.html

## Publish with GitHub Pages

Push the files to the main branch of a GitHub repository. In the repository
settings, open Pages and choose “Deploy from a branch,” then select main and
the repository root.

The .nojekyll file keeps GitHub Pages focused on serving these static files
exactly as written.
