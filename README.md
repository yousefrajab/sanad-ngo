<div align="center">

# سند · Sanad

### Foundation for an NGO management web app (work in progress)
### أساس تطبيق ويب لإدارة عمل مؤسسة أهلية (قيد التطوير)

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3%20%2B%20Volt-FB70A9)
![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20stage-orange)

**English** · [العربية](#-سند--بالعربية)

</div>

---

## Status

This repository is an **early-stage starting point**. It contains the application skeleton only: authentication and an empty dashboard. The NGO-specific features (beneficiaries, projects, reports) have **not been built yet**.

For finished, documented projects from the same author, see:

- [Iwaa](https://github.com/yousefrajab/Iwaa): shelter and aid management platform (TypeScript, React, Node.js, Prisma)
- [Balligh](https://github.com/yousefrajab/Balligh): AI-assisted civic issue reporting (TypeScript, React, Node.js)
- [ReliefFlow](https://github.com/yousefrajab/relief-flow): humanitarian logistics (Laravel 12)

## What is in the code today

- Laravel 12 with **Laravel Breeze** (Livewire + Volt stack)
- Registration, login, email verification and password reset
- Profile page: update name and email, change password, delete account
- A protected `/dashboard` route (placeholder)
- Tailwind CSS 3 and Vite, SQLite by default
- Feature tests for the authentication flows

## Run locally

Requires PHP 8.2+, Composer and Node.js.

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm install && npm run dev
php artisan serve        # http://127.0.0.1:8000
```

Run the tests with `php artisan test`.

## Author

**Yousef R. A. Alkhatib** · Computer Systems Engineer · Gaza, Palestine
[GitHub](https://github.com/yousefrajab) · [LinkedIn](https://www.linkedin.com/in/yousef-al-khateeb) · [Portfolio](https://yousefrajab.github.io/portfolio/) · yousefrajab2018@gmail.com

---

<div dir="rtl" align="right">

## 🇵🇸 سند — بالعربية

### الحالة
هذا المستودع **نقطة بداية في مرحلة مبكرة**: فيه هيكل التطبيق فقط (تسجيل الدخول ولوحة تحكم فارغة). ميزات المؤسسة نفسها (المستفيدون، المشاريع، التقارير) **لم تُبنَ بعد**.

للاطلاع على مشاريع مكتملة وموثّقة لنفس المطوّر: [إيواء](https://github.com/yousefrajab/Iwaa) و[بلّغ](https://github.com/yousefrajab/Balligh) و[ReliefFlow](https://github.com/yousefrajab/relief-flow).

### الموجود في الكود حالياً
- Laravel 12 مع **Laravel Breeze** (حزمة Livewire وVolt).
- التسجيل وتسجيل الدخول وتأكيد البريد واستعادة كلمة المرور.
- صفحة الملف الشخصي: تعديل الاسم والبريد وتغيير كلمة المرور وحذف الحساب.
- مسار `/dashboard` محمي (مؤقت).
- Tailwind CSS وVite، وقاعدة SQLite افتراضياً.

### التشغيل
الأوامر في قسم **Run locally** أعلاه.

</div>
