# ✨ Project Style Guide

## 1. 📁 File & Folder Naming
- Use `kebab-case` for file and folder names.
  - Example: `user-profile.tsx`, `product-list`
- Components start with uppercase: `Header.tsx`, `LoginForm.tsx`

## 2. 🎨 Colors
| Color Name | Hex Code |
|------------|----------|
| Primary    | `#1E40AF` |
| Accent     | `#F59E0B` |
| Background | `#F9FAFB` |
| Text       | `#111827` |

## 3. 🧱 Typography
- Font family: `'Inter', sans-serif`
- Base font size: `16px`
- Headings: Use Tailwind (`text-xl`, `text-2xl`, etc.)
- Avoid inline styles for fonts

## 4. 🔣 Naming Conventions
- CSS classes: Use Tailwind utility classes.
- Variables: Use `camelCase` in JS/TS.
- Components: Use `PascalCase`.

## 5. 🧩 Components
- Reusable components go into `src/components/`
- Each component should:
  - Be in its own folder
  - Have its own CSS/SCSS file if needed
  - Accept `props` and avoid hardcoded data

## 6. ✅ Linting & Formatting
- Use **Prettier** for code formatting.
- Set editor to format on save.
- ESLint rules defined in `.eslintrc.json`

## 7. 📱 Responsive Design
- Use `flex`, `grid`, and `min-w-0` as needed.
- Prefer mobile-first breakpoints: `sm`, `md`, `lg`, `xl`, `2xl`
- Test using DevTools (Ctrl+Shift+M)

## 8. 📦 Packages & Libraries
- UI: Tailwind CSS
- HTTP: Axios
- State: React Context / Redux (if needed)

---

## 9. 💬 Comments & Docs
- Use JSDoc-style comments for functions and complex logic.
- Add comments where logic might be unclear.

## 10. 🧪 Testing (Optional)
- Use `Jest` for unit testing.
- Keep test files next to components: `Component.test.tsx`
