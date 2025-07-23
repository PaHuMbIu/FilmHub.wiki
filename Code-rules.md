# Code Style and Development Guidelines

## 🔧 General Code Style

- Use [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/) for auto-formatting.
- It is mandatory to configure the formatter and linter according to the project.
- All `.ts/.tsx` files must pass linting with no errors.

---

## ⚛️ JSX Writing Rules

### 📏 Structure

- Separate logical blocks in the markup with an empty line.
- Don’t write JSX in a cluttered way — group related elements.

**Example:**
```tsx
<div>
  <header>
    <h2>Add new movie</h2>
    <X/>
  </header>

  <section>
    ...
  </section>
</div>
```

---

## 💬 Commit Rules

- Commits should be small and meaningful  
- Write in English  
- Clearly state what was done and where

**Example:**
![image](https://github.com/user-attachments/assets/35404d2e-d888-4021-9023-d7fcfd723e00)

---

## 🚀 Pull Request Guidelines

✅ Attach a demo video:

- Show how the interface works  
- Demonstrate responsiveness across screen sizes  
- Show button interactions, modal openings, etc.

---

## 📚 Using Icons

- Use the [Lucide Icons](https://lucide.dev/icons/) library  
- If the desired icon is missing — download the `.svg` manually from a reputable source

---

## 🧠 Additional Notes

- Ensure cross-browser compatibility: check properties via [Can I use](https://caniuse.com/)  
- Layout must be responsive and support scaling

