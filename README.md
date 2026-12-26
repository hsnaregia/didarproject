# DIDAR Website

A multi-page Persian-language website created for DIDAR, an augmented-reality (AR) company. The site introduces the product, explains the AR experience, provides usage instructions, and includes company information and contact details.

## Pages

- **Home** — product introduction and promotional media
- **About** — company overview
- **How to use** — illustrated steps for launching the AR experience
- **Contact** — location and contact information
- **Login** — directs visitors to the official product portal; authentication is not implemented in this static website
- **Menu** — shared navigation
- **Admin panel concept** — an early static UI mockup, not a working administration system

## Tech Stack

- HTML
- CSS
- Native video and image assets
- Static multi-page navigation

## Getting Started

No package installation or build step is required.

Run a local static server from the repository root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## External Product

The website links to the DIDAR application at [app.did-ar.ir](https://www.app.did-ar.ir). The application itself is a separate service and is not included in this repository.

## Project Structure

```text
didarproject/
├── about/
├── contact us/
├── how to do/
├── login/
├── menu/
├── panel admin/
├── src/
├── index.html
└── style.css
```

## Important Scope and Security Notes

This repository is a historical static website project. It does not contain a production authentication backend, database, or functional admin system. The former login page used hard-coded demo credentials and redirected to unrelated external websites; those fake credentials have been removed. The login page now points users to the official DIDAR application.

The contact and social links should be verified before production use. Media and the linked application may be hosted separately.
