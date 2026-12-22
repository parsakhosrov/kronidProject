# KRONID

### Three Realms. One Unbreakable System.

**KRONID** is a cinematic, single-page presentation for a three-domain software engineering collective. Built on **Django** and powered by a motion-rich frontend, it introduces three interconnected engineering disciplines through an immersive, scroll-driven experience:

- **ZEUS** — Command & Architecture
- **POSEIDON** — Flow & Infrastructure
- **HADES** — Depth & Foundation

The project pairs Django's lightweight template rendering with custom HTML, CSS, and JavaScript interactions. It is intentionally a presentation-focused website: the current implementation does not include a custom business-logic backend, database-driven content, or a live telemetry service.

---

## Contents

- [Experience](#experience)
- [The Three Realms](#the-three-realms)
- [Technology](#technology)
- [Application Architecture](#application-architecture)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Static Assets](#static-assets)
- [Routes](#routes)
- [Customization](#customization)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Production and Security](#production-and-security)
- [Development Notes](#development-notes)
- [License](#license)

---

## Experience

KRONID is designed as an interactive digital identity rather than a conventional corporate landing page. Its visual language uses an obsidian-black foundation, editorial typography, restrained elemental accents, and carefully timed motion.

### Cinematic opening

- Full-viewport hero section with a dedicated KRONID visual.
- Animated wordmark and a split-curtain intro sequence.
- Pointer-reactive spotlight and desktop parallax movement.
- Interactive entry points into the three realms.

> The preloader percentage is a choreographed animation. It is not connected to actual network, asset-download, or page-load progress.

### Immersive realm sections

Each realm has its own narrative, visual treatment, and procedural canvas animation:

| Realm | Focus | Visual accent | Canvas treatment |
|---|---|---|---|
| **ZEUS** | Technical leadership, command, and architecture | Gold `#E2C792` | Procedural nodes and network connections |
| **POSEIDON** | Infrastructure, transport, and data flow | Blue `#64B5F6` | Animated wave lines and particles |
| **HADES** | Foundations, persistence, and security | Red `#B84A4A` | Floating embers and atmospheric glow |

### Unified Cosmos

An interactive architecture showcase presents the three realms as complementary layers. Selecting a layer updates its inspector panel, while a canvas visualization animates the conceptual flow between them.

### Motion and interaction

- GSAP entrance choreography and scroll-triggered effects.
- Lenis smooth scrolling synchronized with ScrollTrigger.
- Custom magnetic cursor and contextual labels on fine-pointer devices.
- Procedural HTML5 Canvas scenes.
- `IntersectionObserver`-based pausing of canvas animations outside the viewport.
- Responsive layouts and touch-device adjustments.

### Project inquiry interface

The page includes a glassmorphic inquiry modal that can be opened from the navigation or footer. It supports closing through its close control, backdrop click, or the `Escape` key. Realm/scope pills can be selected, and native HTML fields provide browser-side validation.

**The inquiry form is currently frontend-only.** Submitting it displays a local confirmation state; it does not send an email, create a database record, or make a request to a Django endpoint. See [Current Scope and Limitations](#current-scope-and-limitations).

### Additional details

- Live UTC clock in the footer.
- Film-grain overlay.
- Dark editorial design system with responsive typography.
- Google Fonts: Cinzel, Cormorant Garamond, Inter, Syne, and JetBrains Mono.

---

## The Three Realms

The three realms are the conceptual identity of the collective and the organizing principle of the site.

### ZEUS — Command & Architecture

The architectural domain: technical direction, system design, orchestration, and the structure that gives a complex system coherence.

### POSEIDON — Flow & Infrastructure

The infrastructure domain: communication, networking, data movement, and the systems that keep components connected.

### HADES — Depth & Foundation

The foundational domain: persistence, security, integrity, and the lower layers on which dependable systems are built.

These descriptions are part of the site's narrative. They should not be interpreted as documentation of three independently deployed software services.

---

## Technology

### Server-side

| Technology | Usage |
|---|---|
| **Python** | Runtime for the Django project |
| **Django 6.1.4** | Project framework and template/static-file integration |
| **Django `TemplateView`** | Serves the home page from `templates/index.html` |
| **SQLite** | Database configured in the project settings for Django's built-in components |

### Client-side

| Technology | Usage |
|---|---|
| **HTML5** | Page structure and native form controls |
| **CSS3** | Design tokens, responsive layout, gradients, masks, and transitions |
| **Vanilla JavaScript** | Interactions, canvas engines, modal behavior, and UTC clock |
| **GSAP 3.12.5** | Animation timelines and motion choreography |
| **GSAP ScrollTrigger 3.12.5** | Scroll-linked animation behavior |
| **Lenis 1.1.14** | Smooth scrolling |
| **HTML5 Canvas** | Procedural realm and architecture visuals |

### Third-party delivery

The current template loads fonts and JavaScript libraries from external services:

- Google Fonts
- cdnjs (GSAP and ScrollTrigger)
- unpkg (Lenis)

These resources require network access from the visitor's browser. For stricter availability, privacy, or Content Security Policy requirements, consider self-hosting and reviewing the dependencies.

---

## Application Architecture

The current request flow is intentionally simple:

```mermaid
flowchart TD
    A[Visitor] --> B[Django URL Configuration]
    B --> C[TemplateView]
    C --> D[templates/index.html]
    D --> E[HTML response]
    E --> F[Browser renders the page]
    F --> G[CSS and static images]
    F --> H[JavaScript interactions]
    H --> I[GSAP and ScrollTrigger]
    H --> J[Lenis smooth scrolling]
    H --> K[Canvas visual engines]
```

The repository currently contains a standard Django project package and one root URL that renders the landing page. It does **not** currently contain a custom Django app, custom models, API endpoints, or a custom view layer.

The configured SQLite database supports Django's built-in project components, such as the admin and authentication apps. The KRONID landing page itself does not currently read or write application data.

---

## Repository Structure

The repository is organized as follows:

```text
kronidProject/
├── manage.py
├── kronidProject/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── templates/
│   └── index.html
├── static/
│   ├── hero-kronid.jpg
│   ├── realm-zeus.jpg
│   ├── realm-poseidon.jpg
│   └── realm-hades.jpg
└── .gitignore
```

The four image names shown above are the assets referenced by the current template. Keep the filenames and paths synchronized with the `{% static %}` references in `templates/index.html`.

### Django configuration at a glance

The current settings configure:

- Project-level templates through `BASE_DIR / "templates"`.
- Static files through `STATIC_URL` and `STATICFILES_DIRS = [BASE_DIR / "static"]`.
- SQLite at `BASE_DIR / "db.sqlite3"`.
- Django's standard admin, authentication, sessions, messages, and static-files apps.

There is currently no `requirements.txt` in the repository. The setup instructions below install the Django version identified in the project's settings module.

---

## Getting Started

### Prerequisites

- Python installed on your system.
- Git.
- Network access for the external fonts and JavaScript libraries loaded by the page.

### 1. Clone the repository

```bash
git clone https://github.com/parsakhosrov/kronidProject.git
cd kronidProject
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Django

The repository does not currently include a dependency lockfile or `requirements.txt`. Install the Django version specified in the project settings:

```bash
python -m pip install --upgrade pip
python -m pip install "Django==6.1.4"
```

For reproducible future installs, add a `requirements.txt` and keep it synchronized with the project's tested dependencies.

### 4. Check the project and initialize the database

```bash
python manage.py check
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Open the site at:

```text
http://127.0.0.1:8000/
```

### Optional: create an admin account

The Django admin route is enabled. To create a local administrator account:

```bash
python manage.py createsuperuser
```

Then visit:

```text
http://127.0.0.1:8000/admin/
```

The admin interface currently uses Django's built-in functionality; no KRONID-specific admin models are included.

---

## Static Assets

The template uses Django's static template tag to reference the following images:

| Asset | Referenced by | Purpose |
|---|---|---|
| `hero-kronid.jpg` | Hero section | Main full-screen visual |
| `realm-zeus.jpg` | Zeus section | Realm portrait |
| `realm-poseidon.jpg` | Poseidon section | Realm portrait |
| `realm-hades.jpg` | Hades section | Realm portrait |

Place these files directly in the project-level `static/` directory, matching the current template paths.

To check whether Django can locate the hero image:

```bash
python manage.py findstatic hero-kronid.jpg
```

For production, configure `STATIC_ROOT`, collect the assets, and serve the collected files through a suitable web server or static-file storage service:

```bash
python manage.py collectstatic
```

`STATIC_ROOT` is not currently defined in the checked-in settings, so it must be configured as part of production setup.

---

## Routes

The current URL configuration defines two routes:

| URL | Handler | Purpose |
|---|---|---|
| `/` | Django `TemplateView` | Renders `templates/index.html` |
| `/admin/` | Django admin | Built-in administration interface |

There are no additional application routes or API endpoints in the current repository.

---

## Customization

### Visual system

The design tokens are defined near the beginning of the `<style>` block in `templates/index.html`, inside `:root`. This is the central place to update the palette, typography, spacing, and maximum content width.

```css
:root {
  --bg-void: #000000;
  --bg-obsidian: #0A0A0C;
  --bg-elevated: #0F0F13;

  --accent-zeus: #E2C792;
  --accent-poseidon: #64B5F6;
  --accent-hades: #B84A4A;

  --container-max: 1400px;
}
```

### Realm content

The realm copy and section markup live in `templates/index.html`. The interactive Cosmos inspector content is defined in the `cosmosSpecs` JavaScript object. When changing a realm, update its related markup, accent styles, and inspector data consistently.

### Motion and interactions

The JavaScript initialization is located near the end of `templates/index.html`, inside the `DOMContentLoaded` callback. This is where the preloader timeline, hero interactions, canvas engines, Cosmos selector, modal behavior, and UTC clock are initialized.

The external scripts are loaded in the document head. Preserve the dependency order when updating or self-hosting them: GSAP, ScrollTrigger, then Lenis.

---

## Current Scope and Limitations

This section distinguishes implemented behavior from concepts presented by the page.

### The inquiry form does not submit to the server

The current form has no Django `action` endpoint or server-side form handler. Its JavaScript submit listener prevents the default browser submission, hides the form, and displays a confirmation message locally.

Before collecting real inquiries, implement a Django endpoint and:

1. Add a named URL and a server-side view or Django Form.
2. Add the appropriate `method`, `action`, and `{% csrf_token %}` to the form.
3. Validate submitted data on the server.
4. Store the inquiry or send it through a properly configured email provider.
5. Show the success state only after the server confirms the operation.
6. Add rate limiting, spam protection, and an appropriate privacy notice.

The current JavaScript handler must also be revised so that it does not block the intended server submission.

### Architecture values are presentation content

The Cosmos inspector includes values and descriptions such as latency, event throughput, packet loss, and recovery objectives. These are hard-coded frontend content. They are not sourced from a benchmark, production telemetry, monitoring infrastructure, or a live service. Treat them as illustrative unless independently measured and verified.

### The preloader is a visual sequence

The percentage displayed by the preloader is animated over a fixed timeline. It does not measure real asset loading or guarantee that all resources have finished downloading.

### No custom data layer

The current project does not define KRONID-specific models, migrations, APIs, or database-backed content. The page's narrative and interactive inspector data are stored in the template and its JavaScript.

### No automated test suite is included

The repository currently does not provide project-specific automated tests. Run Django's system check and manually test the interactive page in the browsers and viewport sizes you intend to support.

---

## Production and Security

The checked-in settings are development-oriented and must not be used unchanged in a public production deployment.

### Required security changes

- **Replace the exposed `SECRET_KEY`.** The current settings file contains a hard-coded development key. Since the repository is public, generate a new secret and load it from an environment variable. Do not commit the replacement key.
- **Disable debug mode.** Set `DEBUG = False` in production.
- **Configure allowed hosts.** Set `ALLOWED_HOSTS` to the actual hostnames serving the application.
- **Use environment-based configuration.** Keep secrets and deployment-specific values outside source control.
- **Enable HTTPS and secure cookies.** Configure appropriate Django security settings behind your production HTTPS setup.
- **Configure static-file serving.** Define `STATIC_ROOT`, run `collectstatic`, and serve the collected assets.

### Suggested settings pattern

The following is an illustrative pattern, not a drop-in replacement for a complete production configuration:

```python
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
DEBUG = os.environ.get("DJANGO_DEBUG", "False").lower() == "true"
ALLOWED_HOSTS = [
    host.strip()
    for host in os.environ.get("DJANGO_ALLOWED_HOSTS", "").split(",")
    if host.strip()
]

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
STATICFILES_DIRS = [BASE_DIR / "static"]
```

Set the environment variables in your deployment environment. Do not put real secret values in this README or commit them to Git.

### Repository hygiene

The current `.gitignore` excludes `.idea`, `.venv`, and `db.sqlite`, while the Django settings use a database file named `db.sqlite3`. Update `.gitignore` to exclude the actual database filename and other local/generated files. For example:

```gitignore
.idea/
.venv/
__pycache__/
*.py[cod]
db.sqlite3
.env
staticfiles/
```

If a database or secret has already been committed, adding it to `.gitignore` does not remove it from Git history. Remove it from tracking where appropriate and rotate any exposed credentials.

---

## Development Notes

Before submitting a change, check the Django project:

```bash
python manage.py check
```

For frontend changes, also verify:

- All referenced static assets load successfully.
- Navigation anchors and modal controls work with keyboard and touch input.
- The custom cursor is disabled on coarse-pointer devices as intended.
- Canvas animations pause when their sections are outside the viewport.
- The page remains usable when external CDN resources fail or are unavailable.
- Motion and contrast remain comfortable across screen sizes; consider adding and testing a `prefers-reduced-motion` strategy.

---

## License

No `LICENSE` file is currently included in the repository. Until a license is added, the project should not be assumed to grant permission for redistribution, modification, or commercial reuse. Third-party libraries, fonts, and assets remain subject to their own licenses and terms.

---

<p align="center">
  <strong>KRONID</strong><br />
  <sub>Three Realms. One Unbreakable System.</sub>
</p>
