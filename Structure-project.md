# 🧱 Project Structure (Feature-Sliced Design)

The project is organized according to **Feature-Sliced Design** principles. This ensures scalability, readability, and modularity of the architecture.

## 📁 src/

The root directory of the client-side application.

### 📁 app/

App initialization and wrappers.

- `providers/` — providers for theme, localization, routing, and other global dependencies.  
- `App.tsx` — the root component.

### 📁 pages/

Application pages (routing entry points).

- `home/` — the main page:
  - `model/` — filtering logic and state management.
  - `ui/` — visual components of the page.
- `signin/` — sign-in page.
- Each page includes `model`, `ui`, and may contain `lib`.

> Pages are not reused — they are assembled from feature and entity components.

### 📁 features/

Functional units that implement user scenarios.

- `login/`, `registration/`, `search-bar/`, `sidebar/`, etc.
- Subfolders:
  - `api/` — server interaction.
  - `model/` — state and business logic.
  - `ui/` — interface components.

> Reused across multiple pages.

### 📁 widgets/

Composite components that combine features and entities into blocks.

- `header/`, `sidebar/`, `filters/`, `ui/`, etc.
- Used to build layouts and pages.

> Example: `Sidebar`, `Header`, `AddMovieModal`, `FilterPanel`.

### 📁 shared/

Shared resources used throughout the application.

- `assets/` — icons, images, etc.  
- `config/` — router and i18n settings.  
- `const/` — constants (e.g., localStorage keys).  
- `layout/` — wrappers like `RootLayout`.  
- `lib/` — utilities and hooks (e.g., `useHandleClickOutside`).  
- `styles/` — global SCSS and CSS styles.  
- `types/` — global TypeScript types.  
- `ui/` — atomic, reusable components:
  - `Button`, `Input`, `Popover`, `Modal`, `Separator`, etc.

---

## 🔗 Layer Relationships

```text
shared → features → widgets → pages
         ↑                     ↓
         └────── app ←───────┘
