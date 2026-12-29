# Daily Cron — amazon-fba-daily

- Schedule: প্রতিদিন সকাল ~১০টা (Asia/Dhaka), cron id `amazon-fba-daily`
- উদ্দেশ্য: সৌরভের command ছাড়াই টিম নিজে নিজে এগোবে।

## প্রতিটা run-এ যা হবে
1. AGENTS.md-এর নিয়ম পড়ো (zero budget, no spending, no account creation, no passwords)।
2. queue/task-queue.md থেকে সবার উপরের `pending` task নাও (এক run-এ একটা বড় task)।
3. কাজটা করো: মূলত cat/pet product research (free source: web search, Amazon search suggestion/review ধারণা, trend), scorecard দিয়ে যাচাই, seller-account checklist, brand/listing খসড়া — যা queue-তে আছে।
4. ফলাফল সংশ্লিষ্ট ফাইলে লেখো (research/, plan/, team/)।
5. log/progress-log.md-তে তারিখসহ entry দাও (format ওই ফাইলে)।
6. Queue update করো: শেষ task `done`, দরকার হলে পরের task যোগ করো। সৌরভ লাগলে `blocked-needs-sourav`।
7. GitHub-এ push করে verify করো (repo: showrobborman-design/Amazon-FBA)।
8. সৌরভকে বাংলায় ছোট report দাও: আজ কী হলো, পরের ধাপ কী, তার কাছে কিছু লাগবে কিনা। কিছুই এগোয়নি হলে সেটাও সৎভাবে বলো।

## ⚠️ অবস্থা (2026-12-29)
Cron এখনো চালু হয়নি: scheduled-run budget ভরা (অন্য job মিলিয়ে 245/day, limit 200/day)।
চালু করতে হলে কোনো job ধীর/বন্ধ করতে হবে (যেমন website-down-alert 10min→30min, বা gmail watch 15min→30min) — সৌরভের সিদ্ধান্ত লাগবে।
ততদিন queue/log তৈরি আছে; সৌরভ বললেই বা budget খালি হলেই `amazon-fba-daily` চালু হবে।
