# Free Fire Blacklist Letter Bot

## বট যা করে
1. ইউজার `/start` দিলে UID চাইবে।
2. UID পাঠালে, `FF_NAME_API_URL` এ কনফিগার করা API দিয়ে নাম চেক করে দেখাবে।
3. সাথে **🚫 Remove Blacklist** বাটন দেখাবে। ক্লিক করলে Garena-কে পাঠানোর মতো একটি রিকোয়েস্ট লেটার, কোড-ব্লক আকারে পাঠাবে — Telegram-এ সেটার উপর ট্যাপ করলেই কপি হয়ে যাবে।

## ফাইল স্ট্রাকচার
- `bot.py` — মূল বট কোড
- `requirements.txt` — Python লাইব্রেরি
- `Procfile` — Railway/Heroku-স্টাইল স্টার্ট কমান্ড
- `.env.example` — কোন Environment Variable লাগবে তার তালিকা (আসল টোকেন এখানে রাখবেন না)
- `.gitignore` — `.env` ফাইল যেন ভুলে কমিট না হয়

## ১) GitHub-এ আপলোড
```
git init
git add .
git commit -m "Free Fire blacklist letter bot"
git branch -M main
git remote add origin <আপনার-রিপোর-লিংক>
git push -u origin main
```
**টোকেন বা `.env` ফাইল কখনো কমিট করবেন না।**

## ২) Railway-তে ডিপ্লয়
1. Railway → New Project → **Deploy from GitHub repo** → আপনার রিপো সিলেক্ট করুন।
2. **Variables** ট্যাবে গিয়ে যোগ করুন:
   - `BOT_TOKEN` = আপনার নতুন (রিজেনারেট করা) বট টোকেন
   - `FF_NAME_API_URL` = আপনার UID→নাম লুকআপ API (ঐচ্ছিক)
   - `ADMIN_CHAT_ID` = `6298419926` (ঐচ্ছিক — প্রতিটা রিকোয়েস্টের নোটিফিকেশন পেতে)
3. Railway যদি Start Command নিজে থেকে না ধরে, **Settings → Deploy → Start Command** এ লিখুন: `python bot.py`
4. Deploy করলেই বট চালু হয়ে যাবে (polling mode, তাই কোনো পাবলিক URL/পোর্ট লাগবে না)।

## নিরাপত্তা
- টোকেন **কখনো** কোডে হার্ডকোড করবেন না — শুধু Railway Variables-এ রাখুন।
- যে টোকেন একবার চ্যাট/মেসেজে শেয়ার হয়ে গেছে, সেটা এক্সপোজড ধরে নিয়ে @BotFather থেকে Revoke করে নতুন টোকেন নিন।
- `FF_NAME_API_URL` কনফিগার না থাকলেও বট কাজ করবে, শুধু নাম দেখাবে না — Remove Blacklist বাটন ঠিকই কাজ করবে।

## নাম-চেক API কাস্টমাইজ করা
`bot.py`-এর `get_ff_name()` ফাংশনে কমেন্ট করা আছে দুইটা প্যাটার্ন (path-based ও query-param-based)। আপনার আসল API যেভাবে রেসপন্স দেয় (`nickname`, `name`, বা `basicInfo.nickname` ইত্যাদি), সেভাবে ফাংশনটা সামান্য এডজাস্ট করে নিন।
