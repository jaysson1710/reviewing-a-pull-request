---
applyTo: "src/api/**/*.ts"
excludeAgent: "coding-agent" # Optional: restricts this file to code review only
---

# HTML Validation Rules

This guide covers client-side form input validation and markup, syntax, and accessibility checks for HTML files.

## 1. HTML Form Input Validation (Client-Side)

Validate user input directly in HTML using built-in attributes and semantic input types:

| Validation Type | Attribute / Type | Purpose & Example |
| :--- | :--- | :--- |
| **Mandatory Fields** | `required` | Prevents form submission if the field is empty (`<input type="text" required>`). |
| **Email & URLs** | `type="email"`, `type="url"` | Checks for valid email or web address formatting (`<input type="email">`). |
| **Text Length** | `minlength`, `maxlength` | Sets minimum and maximum character limits (`<input type="password" minlength="8">`). |
| **Number Ranges** | `min`, `max`, `step` | Restricts numeric or date ranges and increments (`<input type="number" min="1" max="10" step="1">`). |
| **Custom Formats** | `pattern` | Enforces a regular expression rule (`<input pattern="[0-9]{3}-[0-9]{4}" title="Format: 123-4567">`). |

*Note: Always pair client-side HTML validation with server-side validation, since browser checks can be bypassed.*

## 2. HTML Markup & Code Validation (Syntax & Accessibility)

Check these items so HTML files render properly across browsers and support accessibility:

- **Document Structure:** Start every file with `<!DOCTYPE html>`, include a `lang` attribute on the root tag (`<html lang="en">`), and declare `<meta charset="utf-8">` inside `<head>`.
- **Tag Nesting & Closing:** Ensure all non-void elements have matching closing tags and proper nesting (for example, do not place a `<p>` directly inside a `<ul>` outside of an `<li>`).
- **Unique IDs:** Keep every `id` attribute value unique across the entire HTML document.
- **Image Accessibility:** Include descriptive `alt` attributes on all `<img>` tags (`<img src="logo.png" alt="Company Logo">`).
- **Form Labels:** Connect every form input to a `<label>` using matching `for` and `id` attributes for screen reader support.

## 3. Recommended Validation Tools

- **W3C Markup Validation Service:** Validate HTML by uploading a file, pasting code, or checking a URL.
- **HTMLHint (VS Code Extension):** Catch syntax and attribute errors in real time while editing.
