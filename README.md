
<div align="center">

# 🛍️ Sidka Shop | سیدکا شاپ

**A Digital Store for Online Products & Services**

فروشگاه دیجیتال محصولات و خدمات آنلاین

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/AmirXplus/Site)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[🇺🇸 English](#english) · [🇮🇷 فارسی](#فارسی)

</div>

---

## 🇺🇸 English

## 📌 About

**Sidka Shop** is a digital storefront project built to present online services and digital products through a modern and accessible website.

The project focuses on a clean user interface, responsive layouts, and a straightforward browsing experience.

🌐 **Website:** https://sidkashop.qzz.io

## ✨ Features

- 🛍️ Digital products and services showcase
- 🎨 Modern interface and visual design
- 📱 Responsive layout for mobile and desktop
- 🌐 Static frontend architecture
- ⚡ Lightweight implementation
- 🔧 Easy-to-edit source code

## 🧰 Tech Stack

- HTML5
- CSS3
- JavaScript
- Git

## 📂 Project Structure

```text
Site/
├── index.html
├── assets/
├── README.md
└── LICENSE
```

> This is an example structure. Actual files and directories may differ depending on the current repository version.

## 🚀 Getting Started

Follow the instructions below to download and run the project locally.

### 1. Requirements

You need:

- A modern web browser
- Git (optional, but recommended)
- A code editor such as Visual Studio Code

Python is optional and is only needed if you want to use its built-in local web server.

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/AmirXplus/Site.git
```

Enter the project directory:

```bash
cd Site
```

### 3. Run the Website

**Option A — Open directly**

Find `index.html` inside the project folder and open it with your browser.

**Option B — Use a local development server**

If Python is installed, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

To stop the server, press `Ctrl + C` in the terminal.

## 💻 Platform-specific Instructions

### 🪟 Windows

1. Install Git from [git-scm.com](https://git-scm.com/).
2. Open PowerShell or Command Prompt.
3. Clone the repository:

```powershell
git clone https://github.com/AmirXplus/Site.git
cd Site
```

4. Open the project in Visual Studio Code:

```powershell
code .
```

If the `code` command is unavailable, open Visual Studio Code manually and select **File → Open Folder**.

To run a local server with Python:

```powershell
py -m http.server 8000
```

### 🐧 Linux

Install Git using your distribution's package manager.

For Debian and Ubuntu:

```bash
sudo apt update
sudo apt install git
```

Clone and open the project:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Start the local server:

```bash
python3 -m http.server 8000
```

### 🍎 macOS

Install Git using the Xcode Command Line Tools:

```bash
xcode-select --install
```

Then clone the repository:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Run the local server:

```bash
python3 -m http.server 8000
```

### 📱 Android / Termux

Install Termux from a trusted source such as [F-Droid](https://f-droid.org/packages/com.termux/).

Update packages:

```bash
pkg update && pkg upgrade
```

Install Git:

```bash
pkg install git
```

Clone the project:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

Optionally install Python for local preview:

```bash
pkg install python
python -m http.server 8000
```

Open the following address in your Android browser:

```text
http://127.0.0.1:8000
```

## 🛠️ Editing the Project

You can edit the source code using:

- [Visual Studio Code](https://code.visualstudio.com/)
- [Sublime Text](https://www.sublimetext.com/)
- [Notepad++](https://notepad-plus-plus.org/)
- GitHub's built-in editor

For example, to edit the main page:

1. Open the project folder.
2. Find `index.html`.
3. Open it with your preferred editor.
4. Make your changes.
5. Save the file.
6. Refresh your browser to see the result.

## 🐙 Editing Directly on GitHub

You can make simple changes without downloading the repository.

1. Open the [Sidka Shop repository](https://github.com/AmirXplus/Site).
2. Select the file you want to edit.
3. Click the pencil icon.
4. Make your changes.
5. Scroll down to the commit section.
6. Enter a short description.
7. Click **Commit changes**.

For larger changes, using Git locally is recommended.

## 🔄 Updating Your Local Copy

To download the latest changes:

```bash
git pull origin main
```

If your default branch is not named `main`, replace it with the correct branch name.

## 📤 Uploading Your Changes

After editing the project:

```bash
git add .
git commit -m "Update website"
git push origin main
```

These commands:

- `git add .` stages your changes.
- `git commit` saves them in your local Git history.
- `git push` uploads them to GitHub.

## 🌍 Deployment

Sidka Shop can be deployed using static website hosting services.

### GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch.
6. Select the root directory.
7. Save the settings.

GitHub Pages will publish the website if the repository and account settings support it.

Documentation: https://docs.github.com/pages

### Netlify

1. Sign in to [Netlify](https://www.netlify.com/).
2. Choose **Add new project**.
3. Select **Import an existing project**.
4. Connect your GitHub account.
5. Select the `Site` repository.
6. Configure the publish directory according to the project structure.
7. Deploy the website.

For a simple static HTML project, a build command is usually not required.

### Cloudflare Pages

1. Open [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Select **Workers & Pages**.
3. Create a new Pages project.
4. Connect the GitHub repository.
5. Select the production branch.
6. Configure the build settings.
7. Deploy.

### Vercel

1. Sign in to [Vercel](https://vercel.com/).
2. Select **Add New → Project**.
3. Import the GitHub repository.
4. Review the project settings.
5. Deploy.

## 🌐 Custom Domain

To connect a custom domain:

1. Add your domain in the hosting provider's domain settings.
2. Open your domain registrar's DNS management panel.
3. Add the DNS records required by your hosting provider.
4. Wait for DNS propagation.
5. Enable HTTPS after domain verification.

**Important:** DNS records depend on the hosting provider. Do not remove existing MX records if you use email services on your domain.

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your work.
5. Open a Pull Request.

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## 🇮🇷 فارسی

## 📌 درباره پروژه

**Sidka Shop** یک فروشگاه دیجیتال برای معرفی و ارائه محصولات و خدمات آنلاین است.

هدف پروژه ایجاد یک تجربه کاربری ساده، طراحی مدرن و نمایش مناسب محتوا در دستگاه‌های مختلف است.

🌐 **آدرس وب‌سایت:** https://sidkashop.qzz.io

## ✨ امکانات

- 🛍️ نمایش محصولات و خدمات دیجیتال
- 🎨 رابط کاربری مدرن
- 📱 طراحی واکنش‌گرا برای موبایل و دسکتاپ
- 🌐 ساختار فرانت‌اند استاتیک
- ⚡ پیاده‌سازی سبک
- 🔧 امکان ویرایش آسان سورس‌کد

## 🧰 فناوری‌های استفاده‌شده

- HTML5
- CSS3
- JavaScript
- Git

## 📂 ساختار پروژه

```text
Site/
├── index.html
├── assets/
├── README.md
└── LICENSE
```

> این ساختار صرفاً نمونه‌ای از چیدمان پروژه است و ممکن است با فایل‌های واقعی مخزن تفاوت داشته باشد.

## 🚀 راه‌اندازی پروژه

برای دریافت و اجرای پروژه روی سیستم خود، مراحل زیر را دنبال کنید.

### ۱. پیش‌نیازها

موارد موردنیاز:

- یک مرورگر به‌روز
- Git (اختیاری، اما پیشنهاد می‌شود)
- یک ویرایشگر کد مانند Visual Studio Code

نصب Python الزامی نیست؛ فقط در صورت تمایل به استفاده از سرور محلی داخلی پایتون به آن نیاز دارید.

### ۲. دریافت مخزن

ترمینال را باز کنید و دستور زیر را اجرا کنید:

```bash
git clone https://github.com/AmirXplus/Site.git
```

وارد پوشه پروژه شوید:

```bash
cd Site
```

### ۳. اجرای وب‌سایت

**روش اول — اجرای مستقیم**

فایل `index.html` را در پوشه پروژه پیدا کنید و با مرورگر باز کنید.

**روش دوم — استفاده از سرور محلی**

اگر Python نصب است، دستور زیر را اجرا کنید:

```bash
python -m http.server 8000
```

سپس آدرس زیر را در مرورگر وارد کنید:

```text
http://localhost:8000
```

برای متوقف‌کردن سرور، در ترمینال کلیدهای `Ctrl + C` را فشار دهید.

## 💻 آموزش مخصوص سیستم‌عامل‌ها

### 🪟 ویندوز

۱. Git را از [git-scm.com](https://git-scm.com/) نصب کنید.

۲. PowerShell یا Command Prompt را باز کنید.

۳. مخزن را دریافت کنید:

```powershell
git clone https://github.com/AmirXplus/Site.git
cd Site
```

۴. برای بازکردن پروژه در Visual Studio Code:

```powershell
code .
```

اگر دستور `code` شناخته نشد، برنامه VS Code را دستی باز کنید و از مسیر **File → Open Folder** پوشه پروژه را انتخاب کنید.

برای اجرای سرور محلی با Python:

```powershell
py -m http.server 8000
```

### 🐧 لینوکس

در توزیع‌های مبتنی بر Debian و Ubuntu، برای نصب Git:

```bash
sudo apt update
sudo apt install git
```

سپس پروژه را دریافت کنید:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

اجرای سرور محلی:

```bash
python3 -m http.server 8000
```

### 🍎 مک

برای نصب ابزارهای خط فرمان اپل:

```bash
xcode-select --install
```

سپس مخزن را دریافت کنید:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

اجرای سرور محلی:

```bash
python3 -m http.server 8000
```

### 📱 اندروید / ترموکس

ترموکس را از یک منبع معتبر مانند [F-Droid](https://f-droid.org/packages/com.termux/) نصب کنید.

ابتدا بسته‌ها را به‌روزرسانی کنید:

```bash
pkg update && pkg upgrade
```

نصب Git:

```bash
pkg install git
```

دریافت پروژه:

```bash
git clone https://github.com/AmirXplus/Site.git
cd Site
```

در صورت نیاز به اجرای سرور محلی، Python را نصب کنید:

```bash
pkg install python
python -m http.server 8000
```

حالا در مرورگر گوشی وارد آدرس زیر شوید:

```text
http://127.0.0.1:8000
```

## 🛠️ ویرایش پروژه

برای ویرایش فایل‌های پروژه می‌توانید از ابزارهای زیر استفاده کنید:

- [Visual Studio Code](https://code.visualstudio.com/)
- [Sublime Text](https://www.sublimetext.com/)
- [Notepad++](https://notepad-plus-plus.org/)
- ویرایشگر داخلی GitHub

برای مثال، جهت ویرایش صفحه اصلی:

۱. پوشه پروژه را باز کنید.

۲. فایل `index.html` را پیدا کنید.

۳. فایل را با ویرایشگر دلخواه باز کنید.

۴. تغییرات موردنظر را اعمال کنید.

۵. فایل را ذخیره کنید.

۶. مرورگر را Refresh کنید تا نتیجه را ببینید.

## 🐙 ویرایش مستقیم در GitHub

برای تغییرات ساده نیازی به دانلود پروژه ندارید.

۱. وارد [مخزن Sidka Shop](https://github.com/AmirXplus/Site) شوید.

۲. فایل موردنظر را انتخاب کنید.

۳. روی آیکون مداد کلیک کنید.

۴. تغییرات را اعمال کنید.

۵. به قسمت Commit changes بروید.

۶. یک توضیح کوتاه برای تغییرات بنویسید.

۷. روی **Commit changes** کلیک کنید.

برای تغییرات بزرگ‌تر، استفاده از Git روی سیستم شخصی پیشنهاد می‌شود.

## 🔄 دریافت آخرین تغییرات

برای دریافت نسخه جدید پروژه:

```bash
git pull origin main
```

اگر Branch اصلی مخزن نام دیگری دارد، به‌جای `main` نام همان Branch را وارد کنید.

## 📤 ارسال تغییرات به GitHub

پس از ویرایش فایل‌ها:

```bash
git add .
git commit -m "Update website"
git push origin main
```

کاربرد دستورات:

- `git add .` تغییرات را برای ثبت آماده می‌کند.
- `git commit` تغییرات را در تاریخچه محلی ذخیره می‌کند.
- `git push` تغییرات را به GitHub ارسال می‌کند.

## 🌍 انتشار وب‌سایت

برای انتشار نسخه استاتیک Sidka Shop می‌توانید از سرویس‌های زیر استفاده کنید.

### GitHub Pages

۱. وارد مخزن در GitHub شوید.

۲. به بخش **Settings** بروید.

۳. گزینه **Pages** را انتخاب کنید.

۴. در قسمت **Build and deployment**، گزینه **Deploy from a branch** را انتخاب کنید.

۵. Branch را روی `main` قرار دهید.

۶. پوشه Root را انتخاب کنید.

۷. تنظیمات را ذخیره کنید.

اگر تنظیمات مخزن و حساب کاربری مناسب باشد، GitHub Pages وب‌سایت را منتشر می‌کند.

مستندات: https://docs.github.com/pages

### Netlify

۱. وارد [Netlify](https://www.netlify.com/) شوید.

۲. گزینه **Add new project** را انتخاب کنید.

۳. روی **Import an existing project** کلیک کنید.

۴. حساب GitHub خود را متصل کنید.

۵. مخزن `Site` را انتخاب کنید.

۶. پوشه انتشار را مطابق ساختار پروژه تنظیم کنید.

۷. روی Deploy کلیک کنید.

برای یک پروژه HTML استاتیک ساده معمولاً نیازی به Build Command نیست.

### Cloudflare Pages

۱. وارد [Cloudflare Dashboard](https://dash.cloudflare.com/) شوید.

۲. بخش **Workers & Pages** را باز کنید.

۳. یک پروژه Pages جدید بسازید.

۴. مخزن GitHub را متصل کنید.

۵. Branch اصلی را انتخاب کنید.

۶. تنظیمات Build را بررسی کنید.

۷. پروژه را منتشر کنید.

### Vercel

۱. وارد [Vercel](https://vercel.com/) شوید.

۲. گزینه **Add New → Project** را انتخاب کنید.

۳. مخزن GitHub را Import کنید.

۴. تنظیمات پروژه را بررسی کنید.

۵. روی Deploy کلیک کنید.

## 🌐 اتصال دامنه اختصاصی

برای اتصال دامنه شخصی:

۱. دامنه را در تنظیمات سرویس میزبانی اضافه کنید.

۲. وارد پنل مدیریت DNS دامنه شوید.

۳. رکوردهای موردنیاز سرویس میزبانی را وارد کنید.

۴. منتظر انتشار تغییرات DNS بمانید.

۵. پس از تأیید دامنه، HTTPS را فعال کنید.

**نکته مهم:** رکوردهای DNS به سرویس میزبانی بستگی دارند. اگر از ایمیل اختصاصی دامنه استفاده می‌کنید، رکوردهای MX موجود را بدون بررسی حذف نکنید.

## 🤝 مشارکت

از پیشنهادها، گزارش مشکلات و بهبودهای پروژه استقبال می‌شود.

۱. مخزن را Fork کنید.

۲. یک Branch جدید بسازید.

۳. تغییرات خود را اعمال کنید.

۴. تغییرات را Commit کنید.

۵. یک Pull Request ارسال کنید.

## 📄 مجوز

این پروژه تحت مجوز **MIT** منتشر شده است.

برای اطلاعات بیشتر فایل [LICENSE](LICENSE) را مطالعه کنید.
