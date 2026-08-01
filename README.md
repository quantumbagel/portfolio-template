# Portfolio Template Generator

This repository builds a static, fully responsive developer portfolio site for GitHub Pages using a custom lightweight static site generator.

## Key Features
- **Extremely Customizable**: All portfolio data (user info, sections, projects, experiences, skills) is loaded from a single configuration file (`site.toml`).
- **Clean Devicon Integration**: Includes built-in support for devicons for quick language and tech stack visual badges.
- **Fast Build**: Render and compile templates using Python.
- **GitHub Pages Ready**: Out-of-the-box support for GitHub Actions static deployment.
- **Automatic Redirects**: Handles redirect pages (e.g. `/resume`) through simple TOML configuration keys.

## Project Structure
- `site.toml` - Template data and configuration (user details, projects, skills, etc.)
- `generator.py` - Custom Python script that loads TOML data, resolves templates, and writes static outputs
- `templates/` - HTML templates containing placeholders like `{user.name}`
  - `templates/index.html` - The main layout template
  - `templates/partials/` - Sub-components (experience timeline items, project cards, modals, skills)
  - `templates/redirect.html` - Template used for generating clean redirects
- `index.html` - Recompiled static output page deployed to GitHub Pages
- `pfp.jpg` - Profile image placeholder

---

## How to Use This Template

### 1. Click "Use this template"
Click the **Use this template** button at the top of the GitHub repository page to create a copy in your own account.

### 2. Clone the repository
Clone your copy of the repository to your local computer:
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 3. Customize Your Profile (`site.toml`)
Open `site.toml` in your favorite code editor and customize the data fields:
- **User Information**: Update names, headlines, profile image path, and social links.
- **About/Bio**: Write your bio paragraphs and rotation taglines under the `[content]` key.
- **Experiences**: List professional roles, internship history, or education.
- **Skills**: Group your skills under `languages`, `technologies`, or `tools` with details and dates to calculate automatically.
- **Projects**: Define project cards. You can include links, categories, skills badges, description details, and even image/video gallery slides for modal overlays.

> [!TIP]
> Replace the placeholder `pfp.jpg` with your own profile picture.

### 4. Build and Preview Locally
To compile the template locally and preview your changes:

1. (Optional) Install `htmlmin` to automatically minify the output file size:
   ```bash
   pip install htmlmin
   ```

2. Compile the site:
   ```bash
   python3 generator.py
   ```

3. Launch a local preview server:
   ```bash
   python3 -m http.server 8000
   ```
   Open `http://localhost:8000` in your web browser to check the rendered site.

### 5. Deploy to GitHub Pages
To publish your site online:

1. Go to your repository settings page on GitHub.
2. In the sidebar under **Code and automation**, click **Pages**.
3. Under **Build and deployment** -> **Source**, select **GitHub Actions**.
4. Run `python3 generator.py` locally and commit/push your changes (including the updated `index.html` file) to the `main` branch:
   ```bash
   git add site.toml index.html pfp.jpg
   git commit -m "Update profile details"
   git push origin main
   ```
5. The included GitHub Actions workflow (`.github/workflows/static.yml`) will automatically trigger on push and deploy your compiled site.

---

## Configuration Details

### Redirects
Redirect pages (like `/resume`) are managed under the `[redirects]` table:
```toml
[redirects]
resume = "https://docs.google.com/document/d/your-resume-url/edit"
```
This generates a folder named `resume` containing an `index.html` that automatically redirects visitors to the specified link.

### Template Placeholders
Templates in the `templates/` directory utilize dot-path syntax placeholders:
- `{user.name}`
- `{meta.description}`
- `{content.project_cards_html}`

`generator.py` parses these and injects the corresponding content from `site.toml` or generated HTML sub-blocks during compilation.
