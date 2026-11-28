# Daily Staff Rotation PDF Generator

This tool creates clean, printable PDF schedules for assigning 30 employees to daily workplace duties or task groups. It automatically rotates names each day from a set start date, giving every team member a fair and predictable turn.

Perfect for offices, retail stores, restaurants, warehouses, clinics, and other businesses that need recurring daily assignments.

## ✨ Key Features

- **Automatic Rotation**: Employee names rotate daily based on the number of days since the start date (August 16, 2025)
- **Dual Column Layout**: Shows assignments 1–15 on the right side and 16–30 on the left side in one table
- **Date Range Generation**: Create PDF schedules for multiple days at once
- **Full Customization**: Edit employee names, choose colors, and preview any date
- **Persistent Names**: Names are automatically saved to `names.txt`, so your team list is never lost
- **Professional PDFs**: Date headers include weekdays, with alternating row colors for easy reading
- **Arabic Support Toggle**: Optional Arabic text rendering with right-to-left display

## 🌐 Arabic Mode — When to Use It

Enable Arabic support when:

- Your employee names are written in Arabic, such as نهال, محمد, or طيبة
- You need proper right-to-left text display
- You want headers such as “رقم المهمة | الاسم” instead of “Task # | Name”

Install the additional dependencies:

```bash
pip install arabic-reshaper python-bidi
```

To enable it, set this at the top of the code:

```python
USE_ARABIC = True
```

Set it to `False` for English-only schedules.

## 📱 How It Works

1. Enter a start date; employee names rotate based on the number of days since August 16, 2025.
2. Preview any date to see the exact employee order for that day.
3. Edit employee names; changes save automatically.
4. Choose colors for the schedule.
5. Generate the PDF; files are saved to `Desktop/Parts` using the `MM-DD.pdf` naming format.

## 🛠️ Versions Comparison

| Version | Interface | Colors | Arabic Support | Extras |
| :-- | :-- | :-- | :-- | :-- |
| [v1](Rotating_List_v1.py) | Command line | Fixed | Optional | Basic rotation |
| [v2](Rotating_List_v2.py) | Tkinter GUI | Fully customizable | Optional | Date range, name editing |
| [v3](Rotating_List_v3.py) | Modern CustomTkinter | Color wheel picker | Optional | Weekday headers |

## 🚀 Quick Start (v3 — Recommended)

1. Install the basic requirements:

```bash
pip install fpdf2 customtkinter
```

2. For English and Arabic support, install:

```bash
pip install fpdf2 customtkinter arabic-reshaper python-bidi
```

3. Run the application:

```bash
python v3.py
```

4. Enable Arabic support by setting:

```python
USE_ARABIC = True
```

5. Default employee names are editable and can be a mix of English and Arabic:

```python
English: ["Nathan", "Michael", "Taylor", "Jessica", "Alex", ...]
Arabic:  ["نهال", "محمد", "طيبة", "تسنيم", "الاء", ...]
```

## 🎨 Customization

- **Dates**: Set start and end dates using `YYYY/MM/DD` format
- **Colors**: Customize 8 elements, including headers, row backgrounds, numbers, and borders
- **Language**: Use English or Arabic headers and employee names through the `USE_ARABIC` toggle
- **Font**: Uses Windows fonts, including `MAJALLA.TTF` for Arabic and Arial for English
- **Output**: Saves daily PDFs to the `Desktop/Parts` folder

## 📁 Files Structure

```text
Parts/
├── 08-16.pdf          # Daily PDF schedules, named MM-DD
├── names.txt          # Your saved employee-name list
├── v1.py              # Basic command-line version
├── v2.py              # Tkinter GUI version
└── v3.py              # Modern CustomTkinter GUI version
```

## 💡 Example Output

**English Mode:**

```text
2025/08/16 Friday
Task # | Name     | Task # | Name
16     | Sophia   | 1      | Nathan
17     | Russell  | 2      | Michael
```

**Arabic Mode:**

```text
2025/08/16 الجمعة
رقم المهمة | الاسم    | رقم المهمة | الاسم
16         | شيماء   | 1          | نهال
17         | رسل     | 2          | محمد
```

## 🔧 Requirements

**Core requirements:**

```bash
pip install fpdf2 customtkinter
```

**Optional Arabic support:**

```bash
pip install arabic-reshaper python-bidi
```

## 🙌 Contributing

1. Fork the repository.
2. Toggle `USE_ARABIC` for your language needs.
3. Add fonts, export formats, or new scheduling features.
4. Submit a pull request.

**Easy daily staff-rotation scheduling for any workplace — English or Arabic!**
