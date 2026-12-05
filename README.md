# 🍲 Bangladeshi Open Mess Manager

বাংলাদেশের মেসের **মিল ও বাজারের হিসাবের** ওপেন সোর্স অ্যাপ। সম্পূর্ণ বাংলায়, সম্পূর্ণ ফ্রি।

**Live ব্যবহার করুন:** https://wkazisan.github.io/bangladeshi-open-mess-manager/

**Live use:** https://wkazisan.github.io/bangladeshi-open-mess-manager/

---

## যা যা আছে (Features)

- **পাবলিক ভিউ:** মাসের সারসংক্ষেপ — মোট জমা, মোট বাজার, মোট মিল, অটো মিল রেট, দোকান বাকি, জরিমানা, সদস্য অনুযায়ী কে কত দেবে / পাবে
- **Admin Login + CRM:** সদস্য, জমা, মিল, বাজার, জরিমানা — সব add / edit / delete
- **মিল রেট অটো:** মিল রেট = মোট বাজার ÷ মোট মিল; প্রত্যেকের খরচ = মিল × মিল রেট + জরিমানা
- **বাজার:** বাংলাদেশি মেসের ৬০+ পণ্যের অটোকমপ্লিট (প্রথম অক্ষর লিখলেই নাম আসে), দাম × কেজি/পরিমাণ লিখলেই লাইন টোটাল অটো, দোকান বাকি, রিসিটের ছবি আপলোড
- **PDF ও Excel (CSV) রিপোর্ট:** শুধু Admin ডাউনলোড করতে পারে
- **ব্যাকআপ:** JSON-এ পুরো ডেটা ডাউনলোড ও ফিরিয়ে আনা যায়
- **PWA:** Chrome থেকে Install করে অ্যাপের মতো ব্যবহার করা যায় (ফোন ও ল্যাপটপ)
- **খালি শুরু:** কোনো ডেমো ডেটা নেই — নিজের তথ্য নিজে Add বাটনে যোগ করবেন

## Admin Login

- ডিফল্ট ইউজারনেম: `wkazisan`
- ডিফল্ট পাসওয়ার্ড: `wkazisan`
- ⚠️ প্রথম লগইনের পর **Settings → Admin পাসওয়ার্ড বদলান** থেকে অবশ্যই বদলে নিন।

## ☁️ ক্লাউড ব্যাকআপ (নিজের Firebase সার্ভার)

- ডিফল্টভাবে সব ডেটা শুধু আপনার ব্রাউজারে (localStorage) থাকে — ব্রাউজারের সাইট ডেটা মুছলে সব ডেটা চিরতরে মুছে যায়।
- ক্লাউডে রাখতে চাইলে প্রত্যেকে নিজের ফ্রি Firebase প্রজেক্ট যোগ করতে পারে — দেখুন [CLOUD-SETUP-BANGLA.md](CLOUD-SETUP-BANGLA.md) (ফ্রি Firebase প্রজেক্ট বানানো, asia-south1-এ Firestore, রুলস বসানো, Web অ্যাপ রেজিস্টার, তারপর অ্যাপের Settings → ☁️ ক্লাউড ব্যাকআপ-এ কনফিগ বসানো)।
- কনফিগ শুধু অ্যাপের Settings-এ বসে — এটা কখনো রিপোতে কমিট করবেন না, কাউকে শেয়ার করবেন না।

## নিজে Host করবেন যেভাবে (Deploy your own)

1. এই রিপো Fork করুন
2. আপনার Fork-এ যান: **Settings → Pages → Branch: `main` → Save**
3. কিছুক্ষণ পর আপনার লিংক চালু হবে: `https://<আপনার-ইউজারনেম>.github.io/bangladeshi-open-mess-manager/`
4. ডিফল্টভাবে প্রত্যেকের ডেটা তার নিজের ব্রাউজারে (localStorage) থাকে — একজনের ডেটা আরেকজন দেখতে বা ডাউনলোড করতে পারে না। ক্লাউডে রাখতে চাইলে নিজের ফ্রি Firebase সার্ভার যোগ করুন — দেখুন [CLOUD-SETUP-BANGLA.md](CLOUD-SETUP-BANGLA.md)।

## Contribute করুন

দেখুন [CONTRIBUTING.md](CONTRIBUTING.md) — Fork করে Pull Request খুলুন।

## License

MIT — দেখুন [LICENSE](LICENSE)

---

## Features (English)

- **Public view:** monthly summary — total deposit, total bazar, total meals, auto meal rate, shop credit, fines, per-member settlement (who pays / gets back)
- **Admin login + CRM:** add / edit / delete members, deposits, meals, bazar items, fines
- **Auto meal rate:** meal rate = total bazar ÷ total meals; per-member cost = meals × meal rate + fines
- **Bazar:** autocomplete for 60+ Bangladeshi mess products, price × quantity auto line total, shop credit, receipt photo upload
- **PDF & Excel (CSV) reports:** admin only
- **Backup:** export / import full data as JSON
- **PWA:** installable from Chrome, works like an app on phone and laptop
- **Starts empty:** no demo data — add your own with the Add buttons

## Default admin login

- Username: `wkazisan`
- Password: `wkazisan`
- ⚠️ Change it after first login from **Settings**.

Cloud backup: by default data lives only in the browser (localStorage) — add your own free Firebase server, see [CLOUD-SETUP-BANGLA.md](CLOUD-SETUP-BANGLA.md) (Bangla guide); the config goes in the app's Settings and is never committed to the repo.
