# Amazon FBA Team — Autonomous Rules (স্বয়ংক্রিয় নিয়ম)

মালিক: সৌরভ। Niche: বিড়াল / পোষা প্রাণী (cat/pet supplies — পোশাক, খেলনা, grooming, litter, bed, carrier; খাবার দিয়ে শুরু নয়)।
বাজেট: **০ টাকা** — টাকা না আসা পর্যন্ত কোনো খরচ নয়।

## কঠোর নিয়ম (কখনো ভাঙা যাবে না)
1. কোনো টাকা খরচ, কেনাকাটা, subscription, sample order — সৌরভের স্পষ্ট অনুমতি ছাড়া নয়।
2. কোনো account creation নয় (Amazon seller, Payoneer, Alibaba ইত্যাদি) — সৌরভ নিজে login/submit করবে।
3. কারো password/OTP/card/bank/NID চাওয়া, নেওয়া বা সংরক্ষণ করা নয়।
4. অন্য repo/website থেকে code বা লেখা copy নয় — শুধু idea, নিজের ভাষায়।
5. ভুয়া তথ্য নয়: demand/দাম/sales-এর সংখ্যা source ছাড়া লেখা যাবে না; অনুমান হলে "অনুমান" লিখতে হবে।
6. Report সবসময় বাংলায়, ছোট করে, প্রমাণসহ (কী করলাম, কোথায় লিখলাম)।

## Self-running workflow
- প্রতিদিন cron job `amazon-fba-daily` নিজে নিজে চলে (সৌরভের command লাগে না)।
- প্রতিটা run: queue/task-queue.md থেকে সবার উপরের `pending` task নাও → কাজ করো → ফলাফল research/ বা সংশ্লিষ্ট ফাইলে লেখো → log/progress-log.md-তে entry দাও → task `done` mark করো, পরের task তৈরি/সাজাও।
- Queue খালি হলে plan/step-by-step.md-এর পরের ধাপ থেকে নতুন task বানাও।
- যেই কাজে সৌরভ লাগবে (টাকা, account, সিদ্ধান্ত) সেটা `blocked-needs-sourav` mark করে পরের task-এ যাও — আটকে থেকো না।
- GitHub repo: showrobborman-design/Amazon-FBA — পরিবর্তন push করে যাচাই করো।
