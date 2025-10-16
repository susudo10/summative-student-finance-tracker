# Student Finance Tracker

A responsive web application for students to track expenses with advanced regex validation and search. **YOUTUBE LINK** [unlisted link](https://www.youtube.com/watch?v=WaITK5MpOfI)

---

## 🚀 Features

- **Transaction Management:** Add, edit, delete expenses  
- **Budget Tracking:** Monthly budget with progress indicators  
- **Regex Search:** Advanced pattern matching in transactions  
- **Data Persistence:** Uses `localStorage` with JSON import/export  
- **Responsive Design:** Mobile-first with 3 breakpoints (360px, 768px, 1024px)

---

## 📁 Project Structure

```
student-finance-tracker/
├── index.html
├── styles/
│   ├── main.css
└── scripts/
    ├── main.js
```

---

## 🧩 Data Model

```javascript
{
  id: "rec_0001",
  description: "Lunch at cafeteria",
  amount: 12.50,
  category: "Food",
  date: "2025-09-29",
  createdAt: "2025-09-29T10:30:00.000Z",
  updatedAt: "2025-09-29T10:30:00.000Z"
}
```

---

## 🔍 Regex Validation

### Required Patterns

| Pattern | Purpose | Example |
|----------|----------|----------|
| `/^\S(?:.*\S)?$/` | No leading/trailing spaces | ✅ Valid: `"Lunch"` <br> ❌ Invalid: `" Lunch "` |
| `/^(0|[1-9]\d*)(\.\d{1,2})?$/` | Currency format | ✅ `"12.50"` <br> ❌ `"12.5"` |
| `/^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$/` | Date format | ✅ `"2025-09-25"` |
| `/^[A-Za-z]+(?:[ -][A-Za-z]+)*$/` | Category names | ✅ `"Food"`, `"Student-Fees"` |

### Advanced Pattern

```
/\b(\w+)\s+\1\b/i
```

Detects **duplicate words** (e.g., “coffee coffee”).

---

## 🔎 Search Examples

- **Simple text:** `coffee`  
- **Regex pattern:** `/food|transport/`  
- **Find amounts:** `/\.\d{2}\b/` (transactions with cents)  
- **Case-insensitive:** `/COFFEE/i`

---

## ⚙️ Setup

1. Download all project files  
2. Open `index.html` in a browser  
3. Start adding transactions  
4. Test regex patterns in `tests.html`

---

## 🌐 Browser Support

- Chrome 61+  
- Firefox 60+  
- Safari 10.1+  
- Edge 16+

---

## ♿ Accessibility

- WCAG 2.1 AA compliant  
- Full keyboard navigation  
- ARIA labels and live regions  
- “Skip to content” link  
- High contrast support

---

## 💡 Usage

- **Add Transaction:** Fill form with validated fields  
- **Edit:** Click edit button to modify existing record  
- **Search:** Use regex patterns in the search box  
- **Budget:** Set monthly limit in Settings  
- **Export:** Download JSON data for backup  

All data automatically saves to browser **localStorage**.

---
