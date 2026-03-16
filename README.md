# 📋 Form Validator

A clean, client-side registration form with real-time JavaScript validation — no libraries, no frameworks, just vanilla HTML, CSS, and JS.

---

## 🖥️ Demo

Fill out the registration form and hit **Register**. Each field is validated on submit, with instant visual feedback (red for errors, green for success).

---

## ✨ Features

- ✅ **Username** — required field check
- ✅ **Email** — format validation using Regular Expressions (RegEx)
- ✅ **Phone Number** — must be exactly 11 digits
- ✅ **Password** — minimum 8 characters enforced
- ✅ **Confirm Password** — must match the password field
- 👁️ **Show Password** toggle — reveals/hides password fields via checkbox
- 🚫 **Browser default validation disabled** (`novalidate`) — fully custom JS validation
- 🎉 **Success alert** on valid form submission

---

## 📁 Project Structure

```
form-validator/
│
├── index.html       # Form markup and structure
├── style.css        # Styling, error/success states
└── script.js        # All validation logic
```

---

## 🚀 Getting Started

No installation or dependencies required.

### Option A — Using Git (if you have Git installed)

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/form-validator.git
   ```

2. **Open in your browser**
   ```bash
   cd form-validator
   open index.html
   ```
   Or simply double-click `index.html` to open it in your browser.

---

### Option B — Without Git (download as ZIP)

> 👉 Use this option if you don't have Git or Git Bash installed on your PC.

1. Go to the repository page on GitHub
2. Click the green **`<> Code`** button near the top right
3. Select **"Download ZIP"** from the dropdown
4. Once downloaded, **right-click** the ZIP file and select **"Extract All"** (Windows) or **"Open"** (Mac)
5. Open the extracted folder and **double-click `index.html`** — it will open directly in your browser

> ✅ No terminal, no Git, no setup needed — it just works!

---

## 🧠 How It Works

### Validation Flow

When the user clicks **Register**, the form's `submit` event fires. `event.preventDefault()` stops the page from reloading, and the `validateInputs()` function runs all checks sequentially.

```
Submit clicked
     │
     ▼
event.preventDefault()
     │
     ▼
validateInputs()
     ├── Username   → empty check
     ├── Email      → empty check + RegEx format check
     ├── Phone      → empty check + 11-digit RegEx check
     ├── Password   → empty check + length >= 8
     └── Confirm    → empty check + must match password
          │
          ▼
   isFormValid === true?
          │
    Yes ──┴── alert('Registration successful!')
```

### Visual Feedback

Each input is wrapped in a `.form-control` div. The helper functions toggle CSS classes to reflect the field's state:

| State   | CSS Class              | Effect                        |
|---------|------------------------|-------------------------------|
| Default | `form-control`         | Normal border                 |
| Error   | `form-control error`   | Red border + error message    |
| Success | `form-control success` | Green border                  |

### Show Password Toggle

A checkbox listens for the `change` event and dynamically switches the `type` attribute of both password fields between `"password"` and `"text"`.

---

## 🔍 Validation Rules Summary

| Field            | Rule                                      |
|------------------|-------------------------------------------|
| Username         | Cannot be empty                           |
| Email            | Cannot be empty; must match email format  |
| Phone            | Cannot be empty; must be exactly 11 digits|
| Password         | Cannot be empty; minimum 8 characters    |
| Confirm Password | Cannot be empty; must match password      |

---

## 🛠️ Built With

- **HTML5** — Semantic form structure
- **CSS3** — Custom styling and state classes
- **Vanilla JavaScript (ES6)** — DOM manipulation, event handling, RegEx

---

## 📚 Concepts Covered

This project is great for learning and practicing:

- DOM selection (`getElementById`, `querySelector`)
- Event listeners (`submit`, `change`)
- `event.preventDefault()`
- Conditional statements and form logic
- Regular Expressions (RegEx) for pattern matching
- Dynamic CSS class manipulation
- Boolean flags for overall form validity

---

## 🤝 Contributing

Pull requests are welcome! If you find a bug or want to add a feature (e.g., password strength meter, real-time validation on `input` events), feel free to fork and submit a PR.

---
