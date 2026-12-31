# Cleaning Persian data: letters, digits, dates

A hands-on notebook (Persian, with short English notes) about three common faults of Persian data, shown on two real public datasets:

| Fault | What the notebook finds |
|---|---|
| Arabic "ي" and "ك" among Persian "ی" and "ک" | 125 of 101,702 place names; 36 names were counted twice |
| Persian decimal and thousands separators | `float("۱۲٫۵")` fails in Python |
| Jalali dates read as Gregorian | pandas gives no warning; the correct conversion is checked against 1,648 date pairs |

**[Open the notebook](persian_data_cleaning.ipynb)** - the outputs are saved, so it can be read without running.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook persian_data_cleaning.ipynb
```

The notebook downloads its two data files (about 7 MB) from GitHub, at a fixed commit.

## Data sources

- Place names of Iran: [masterking32/iran-states-cities-districts](https://github.com/masterking32/iran-states-cities-districts), MIT
- Table with Jalali and Gregorian dates: [BaseMax/USD-Nima-Iran-Rate-Dataset](https://github.com/BaseMax/USD-Nima-Iran-Rate-Dataset), MIT. Only the two date columns are used.

---

<div dir="rtl" align="right">

# پاک‌سازی دادهٔ فارسی: حرف، رقم، تاریخ

دفترچه‌ای عملی دربارهٔ سه خطای رایج دادهٔ فارسی، روی دو مجموعه‌دادهٔ عمومی و واقعی:

- **«ي» و «ك» عربی میان «ی» و «ک» فارسی:** در ۱۲۵ نام از ۱۰۱٬۷۰۲ نام مکان. به همین خاطر ۳۶ نام دو بار شمرده می‌شد.
- **ممیز و جداکنندهٔ هزارگان فارسی:** پایتون «۱۲٫۵» را عدد نمی‌شناسد.
- **تاریخ شمسی که میلادی خوانده می‌شود:** ابزار هشداری نمی‌دهد. تبدیل درست با ۱٬۶۴۸ جفت تاریخ سنجیده شده است.

نتیجه‌ها در خود دفترچه ذخیره شده‌اند و بدون اجرا هم می‌شود آن را خواند.

</div>

License: MIT
