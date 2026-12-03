
<div align="center">

# 🛍️ Sidka Shop | سیدکا شاپ

**Digital Services & Products Store**

A modern Persian digital storefront for online products, subscriptions, and custom development services.

فروشگاه دیجیتال سیدکا؛ ارائه‌دهنده محصولات، اشتراک‌ها و خدمات توسعه وب و ربات

[![Website](https://img.shields.io/badge/Website-Visit-8A2BE2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sidkashop.us.ci/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/AmirXplus/Site)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[🇺🇸 English](#-english) · [🇮🇷 فارسی](#-فارسی)

</div>

---

## 🇺🇸 English

## 📌 About

**Sidka Shop** is a digital storefront built to showcase and manage the presentation of online services and digital products.

The website provides a structured shopping experience with dedicated pages for products, service information, payment instructions, and support requests.

It is built with a lightweight frontend architecture using HTML, CSS, and JavaScript.

🌐 **Live Website:** https://sidkashop.us.ci/

## ✨ Features

- 🛍️ Digital products and services catalog
- 💳 Dedicated payment and order pages
- 🧾 Payment receipt image submission
- 📩 Telegram-based order communication
- 🎫 Support ticket submission
- 📱 Responsive user interface
- 🌗 Dark and light theme support
- 💾 Theme preference persistence
- ❓ Frequently asked questions
- 🔎 SEO metadata and structured data
- 🗺️ Sitemap and robots.txt configuration

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Layout, styling, and responsive design |
| JavaScript | UI interactions and application logic |
| Git | Version control |
| Vazirmatn | Persian typography |
| Schema.org | Structured data |

## 📂 Project Structure

```text
Site/
├── Logo.png
├── core.js
├── features.html
├── index.html
├── pages.css
├── pay.html
├── robots.txt
├── script.js
├── sitemap.xml
├── style.css
├── ticket.html
├── README.md
└── LICENSE
```

### 📄 Important Files

| File | Description |
|---|---|
| `index.html` | Main storefront and product catalog |
| `features.html` | Telegram Self features page |
| `pay.html` | Payment and receipt submission page |
| `ticket.html` | Custom service and support requests |
| `core.js` | Shared application utilities and configuration |
| `script.js` | Main page interactions and theme handling |
| `style.css` | Main website styling |
| `pages.css` | Shared styling for secondary pages |
| `Logo.png` | Website logo and favicon |
| `robots.txt` | Search engine crawling rules |
| `sitemap.xml` | Search engine sitemap |

## 🧩 How It Works

### 1. Main Storefront

The homepage displays the available products and services.

Visitors can explore product information, view pricing, navigate to dedicated pages, and contact support.

### 2. Product and Service Pages

The website separates different operations into dedicated pages:

- `features.html` displays information about Telegram Self features.
- `pay.html` handles the payment form.
- `ticket.html` provides a way to submit custom requests.

### 3. Payment Submission

The payment page provides:

- Product and price information
- Payment instructions
- Receipt image selection
- Telegram username input
- Contact number input
- Optional order description
- Upload progress feedback
- Retry and error handling

The shared `core.js` file provides common utilities used by the payment workflow.

### 4. Telegram Communication

Order and support workflows are designed around Telegram communication, allowing submitted information to be reviewed by the support team.

> Payment and upload integrations depend on the configured backend or receiving endpoint.

### 5. Theme Management

The main page supports dark and light themes.

The selected preference is stored locally in the browser so that it can be restored during later visits.

## 🚀 Getting Started

### Requirements

- A modern web browser
- Git (recommended)
- A code editor
- Python (optional, for local preview)

### 1. Clone the Repository

```bash
git clone https://github.com/AmirXplus/Site.git
```

### 2. Enter the Project Directory

```bash
cd Site
```

### 3. Run Locally

The simplest way is to open `index.html` in your browser.

For a more reliable local preview, use Python:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

To stop the server, press `Ctrl + C`.

> Python is only an optional development server. It is not a required application dependency.

## 💻 Platform Setup

### 🪟 Windows

Install Git from [git-scm.com](https://git-scm.com/).

Open PowerShell:

```powershell
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Open the folder in VS Code:

```powershell
code .
```

If Python is installed:

```powershell
py -m http.server 8000
```

### 🐧 Linux

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install git python3
```

Clone the repository:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Run the local server:

```bash
python3 -m http.server 8000
```

### 🍎 macOS

Install Apple's command-line tools:

```bash
xcode-select --install
```

Clone the repository:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Run:

```bash
python3 -m http.server 8000
```

### 📱 Android / Termux

Update Termux:

```bash
pkg update && pkg upgrade
```

Install Git and Python:

```bash
pkg install git python
```

Clone the project:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Start the server:

```bash
python -m http.server 8000
```

Open this address in your mobile browser:

```text
http://127.0.0.1:8000
```

## 🛠️ Development

### Editing HTML

Use HTML files to modify the website structure and content.

For example:

- `index.html` — homepage
- `pay.html` — payment interface
- `ticket.html` — support request interface

### Editing CSS

Use:

- `style.css` for the main storefront
- `pages.css` for secondary pages

### Editing JavaScript

Use:

- `script.js` for homepage behavior
- `core.js` for shared functionality

After making changes, save the files and refresh the browser.

## 🐙 GitHub Editing

For quick edits:

1. Open the repository.
2. Select the file you want to modify.
3. Click the pencil icon.
4. Edit the source.
5. Enter a commit message.
6. Click **Commit changes**.

Repository: https://github.com/AmirXplus/Site

## 🔄 Updating the Repository

Download the latest changes:

```bash
git pull origin main
```

Upload your modifications:

```bash
git add .
git commit -m "Update Sidka Shop"
git push origin main
```

## 🌍 Deployment

Sidka Shop is a static frontend project and can be deployed through static hosting providers.

### Netlify

1. Sign in to Netlify.
2. Select **Add new project**.
3. Import an existing GitHub repository.
4. Choose `AmirXplus/Site`.
5. Select the production branch.
6. Configure the publish directory.
7. Deploy the website.

For a simple static website, a build command is generally unnecessary.

### GitHub Pages

1. Open repository Settings.
2. Select Pages.
3. Choose **Deploy from a branch**.
4. Select `main`.
5. Select the root directory.
6. Save the settings.

Documentation: https://docs.github.com/pages

### Cloudflare Pages

1. Open Cloudflare Dashboard.
2. Select Workers & Pages.
3. Create a Pages project.
4. Connect your GitHub repository.
5. Select the production branch.
6. Configure the build settings.
7. Deploy.

### Vercel

1. Sign in to Vercel.
2. Import the GitHub repository.
3. Select the project.
4. Review the deployment settings.
5. Deploy.

## 🌐 Custom Domain

To connect a custom domain:

1. Add your domain in the hosting provider's dashboard.
2. Open your domain registrar's DNS settings.
3. Add the DNS records required by the hosting provider.
4. Verify domain ownership.
5. Wait for DNS propagation.
6. Enable HTTPS.

Do not remove existing DNS records unless you understand their purpose.

## 🔐 Security Notes

- Never commit private API tokens or server credentials.
- Keep payment processing and sensitive configuration on a secure backend.
- Avoid publishing personal payment information.
- Validate uploaded files on the server side.
- Use HTTPS for production deployments.

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your work.
5. Open a Pull Request.

## 📄 License

This project is licensed under the **MIT License**.

See [LICENSE](LICENSE) for details.

---

## 🇮🇷 فارسی

## 📌 درباره پروژه

**Sidka Shop** یک فروشگاه دیجیتال برای معرفی و ارائه محصولات و خدمات آنلاین است.

این وب‌سایت با ساختاری سبک و چندصفحه‌ای طراحی شده و بخش‌های مختلفی برای نمایش محصولات، معرفی امکانات، پرداخت و ارتباط با پشتیبانی دارد.

🌐 **وب‌سایت:** https://sidkashop.us.ci/

## ✨ امکانات

- 🛍️ نمایش محصولات و خدمات دیجیتال
- 💳 صفحه اختصاصی پرداخت و ثبت سفارش
- 🧾 امکان انتخاب و ارسال تصویر رسید
- 📩 ارتباط با پشتیبانی از طریق تلگرام
- 🎫 ثبت درخواست و تیکت پشتیبانی
- 📱 طراحی واکنش‌گرا
- 🌗 پشتیبانی از تم روشن و تاریک
- 💾 ذخیره انتخاب تم در مرورگر
- ❓ بخش سؤالات متداول
- 🔎 متادیتای سئو و داده‌های ساختاریافته
- 🗺️ فایل‌های Sitemap و Robots

## 🧰 فناوری‌های استفاده‌شده

| فناوری | کاربرد |
|---|---|
| HTML5 | ساختار صفحات |
| CSS3 | طراحی، استایل و واکنش‌گرایی |
| JavaScript | تعاملات و منطق رابط کاربری |
| Git | مدیریت نسخه‌ها |
| Vazirmatn | نمایش متن فارسی |
| Schema.org | داده‌های ساختاریافته |

## 📂 ساختار پروژه

```text
Site/
├── Logo.png
├── core.js
├── features.html
├── index.html
├── pages.css
├── pay.html
├── robots.txt
├── script.js
├── sitemap.xml
├── style.css
├── ticket.html
├── README.md
└── LICENSE
```

### 📄 معرفی فایل‌های مهم

| فایل | توضیحات |
|---|---|
| `index.html` | صفحه اصلی و فروشگاه |
| `features.html` | صفحه معرفی امکانات سلف تلگرام |
| `pay.html` | صفحه پرداخت و ارسال رسید |
| `ticket.html` | ثبت درخواست خدمات و پشتیبانی |
| `core.js` | توابع و تنظیمات مشترک |
| `script.js` | تعاملات صفحه اصلی و مدیریت تم |
| `style.css` | استایل اصلی وب‌سایت |
| `pages.css` | استایل صفحات داخلی |
| `Logo.png` | لوگو و آیکون وب‌سایت |
| `robots.txt` | تنظیمات خزیدن موتورهای جست‌وجو |
| `sitemap.xml` | نقشه سایت |

## 🧩 نحوه عملکرد

### ۱. فروشگاه اصلی

صفحه اصلی محصولات و خدمات موجود را نمایش می‌دهد.

کاربر می‌تواند اطلاعات محصولات را مشاهده کند، قیمت‌ها را بررسی کند و از طریق لینک‌های اختصاصی وارد بخش‌های دیگر شود.

### ۲. صفحات محصولات و خدمات

هر بخش در صفحه اختصاصی خودش قرار دارد:

- `features.html` برای نمایش امکانات سلف تلگرام
- `pay.html` برای تکمیل فرایند پرداخت
- `ticket.html` برای ثبت درخواست خدمات اختصاصی

### ۳. سیستم ارسال رسید

صفحه پرداخت امکانات زیر را ارائه می‌دهد:

- نمایش نام محصول و مبلغ
- نمایش اطلاعات پرداخت
- انتخاب تصویر رسید
- دریافت آیدی تلگرام
- دریافت شماره تماس
- توضیحات اختیاری سفارش
- نمایش درصد پیشرفت آپلود
- مدیریت خطا و تلاش مجدد

فایل `core.js` توابع مشترک موردنیاز این فرایند را فراهم می‌کند.

### ۴. ارتباط با تلگرام

فرایندهای ثبت سفارش و پشتیبانی بر پایه ارتباط با تلگرام طراحی شده‌اند تا اطلاعات ثبت‌شده برای بررسی توسط پشتیبانی ارسال شوند.

> عملکرد آپلود و ارسال اطلاعات به تنظیمات سرویس دریافت‌کننده وابسته است.

### ۵. مدیریت تم

صفحه اصلی از تم روشن و تاریک پشتیبانی می‌کند.

انتخاب کاربر در مرورگر ذخیره می‌شود تا در بازدیدهای بعدی نیز قابل بازیابی باشد.

## 🚀 راه‌اندازی پروژه

### پیش‌نیازها

- مرورگر به‌روز
- Git (پیشنهاد می‌شود)
- ویرایشگر کد
- Python (اختیاری برای پیش‌نمایش محلی)

### ۱. دریافت پروژه

```bash
git clone https://github.com/AmirXplus/Site.git
```

### ۲. ورود به پوشه

```bash
cd Site
```

### ۳. اجرای پروژه

می‌توانید فایل `index.html` را مستقیماً با مرورگر باز کنید.

برای پیش‌نمایش بهتر، سرور محلی پایتون را اجرا کنید:

```bash
python -m http.server 8000
```

سپس وارد آدرس زیر شوید:

```text
http://localhost:8000
```

برای توقف سرور، `Ctrl + C` را فشار دهید.

> نصب Python الزامی نیست و فقط برای اجرای سرور محلی استفاده می‌شود.

## 💻 راه‌اندازی در سیستم‌عامل‌های مختلف

### 🪟 ویندوز

Git را از [git-scm.com](https://git-scm.com/) نصب کنید.

PowerShell را باز کنید:

```powershell
git clone https://github.com/AmirXplus/Site.git
cd Site
```

بازکردن پروژه در VS Code:

```powershell
code .
```

اجرای سرور محلی:

```powershell
py -m http.server 8000
```

### 🐧 لینوکس

در Debian و Ubuntu:

```bash
sudo apt update
sudo apt install git python3
```

دریافت پروژه:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

اجرای سرور:

```bash
python3 -m http.server 8000
```

### 🍎 مک

نصب ابزارهای خط فرمان:

```bash
xcode-select --install
```

دریافت پروژه:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

اجرای سرور:

```bash
python3 -m http.server 8000
```

### 📱 اندروید / ترموکس

به‌روزرسانی بسته‌ها:

```bash
pkg update && pkg upgrade
```

نصب ابزارها:

```bash
pkg install git python
```

دریافت پروژه:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

اجرای سرور:

```bash
python -m http.server 8000
```

در مرورگر گوشی وارد شوید:

```text
http://127.0.0.1:8000
```

## 🛠️ توسعه و ویرایش

### ویرایش HTML

برای تغییر ساختار و محتوای صفحات از فایل‌های HTML استفاده کنید.

- `index.html` صفحه اصلی
- `pay.html` صفحه پرداخت
- `ticket.html` صفحه ثبت درخواست

### ویرایش CSS

- `style.css` برای ظاهر اصلی فروشگاه
- `pages.css` برای صفحات داخلی

### ویرایش JavaScript

- `script.js` برای عملکرد صفحه اصلی
- `core.js` برای توابع مشترک

پس از ذخیره تغییرات، مرورگر را Refresh کنید.

## 🐙 ویرایش در GitHub

۱. وارد مخزن شوید.

۲. فایل موردنظر را انتخاب کنید.

۳. روی آیکون مداد کلیک کنید.

۴. کد را ویرایش کنید.

۵. پیام Commit بنویسید.

۶. روی **Commit changes** کلیک کنید.

مخزن: https://github.com/AmirXplus/Site

## 🔄 به‌روزرسانی مخزن

برای دریافت تغییرات جدید:

```bash
git pull origin main
```

برای ارسال تغییرات خودتان:

```bash
git add .
git commit -m "Update Sidka Shop"
git push origin main
```

## 🌍 انتشار وب‌سایت

این پروژه از نوع فرانت‌اند استاتیک است و می‌توان آن را روی سرویس‌های میزبانی استاتیک منتشر کرد.

### Netlify

۱. وارد Netlify شوید.

۲. گزینه Add new project را انتخاب کنید.

۳. مخزن GitHub را Import کنید.

۴. مخزن `AmirXplus/Site` را انتخاب کنید.

۵. Branch اصلی را مشخص کنید.

۶. پوشه انتشار را تنظیم کنید.

۷. وب‌سایت را Deploy کنید.

### GitHub Pages

۱. وارد Settings مخزن شوید.

۲. گزینه Pages را انتخاب کنید.

۳. گزینه **Deploy from a branch** را انتخاب کنید.

۴. Branch را روی `main` قرار دهید.

۵. پوشه Root را انتخاب کنید.

۶. تنظیمات را ذخیره کنید.

مستندات: https://docs.github.com/pages

### Cloudflare Pages

۱. وارد Cloudflare Dashboard شوید.

۲. بخش Workers & Pages را باز کنید.

۳. پروژه Pages بسازید.

۴. GitHub را متصل کنید.

۵. مخزن و Branch را انتخاب کنید.

۶. تنظیمات انتشار را بررسی کنید.

۷. پروژه را منتشر کنید.

### Vercel

۱. وارد Vercel شوید.

۲. مخزن GitHub را Import کنید.

۳. پروژه را انتخاب کنید.

۴. تنظیمات انتشار را بررسی کنید.

۵. Deploy را اجرا کنید.

## 🌐 اتصال دامنه اختصاصی

۱. دامنه را در سرویس میزبانی اضافه کنید.

۲. وارد پنل DNS دامنه شوید.

۳. رکوردهای موردنیاز سرویس را تنظیم کنید.

۴. مالکیت دامنه را تأیید کنید.

۵. منتظر انتشار DNS بمانید.

۶. HTTPS را فعال کنید.

رکوردهای قبلی DNS را بدون اطلاع از کاربردشان حذف نکنید.

## 🔐 نکات امنیتی

- توکن‌های خصوصی و اطلاعات سرور را در مخزن عمومی قرار ندهید.
- پردازش پرداخت و تنظیمات حساس را به بک‌اند امن منتقل کنید.
- اطلاعات شخصی و پرداختی را در کد عمومی قرار ندهید.
- فایل‌های آپلودی را در سمت سرور اعتبارسنجی کنید.
- برای نسخه منتشرشده از HTTPS استفاده کنید.

## 🤝 مشارکت

از پیشنهادها، گزارش خطاها و بهبودهای پروژه استقبال می‌شود.

۱. مخزن را Fork کنید.

۲. یک Branch جدید بسازید.

۳. تغییرات را اعمال کنید.

۴. Commit کنید.

۵. Pull Request ارسال کنید.

## 📄 مجوز

این پروژه تحت مجوز **MIT** منتشر شده است.

برای جزئیات بیشتر فایل [LICENSE](LICENSE) را مطالعه کنید.
