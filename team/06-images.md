# Images Agent

কাজ: product ছবি পরিকল্পনা, AI image prompt, main image নিয়ম

নিয়ম: টাকা খরচ নয়, password নয়, প্রমাণসহ Bangla report, ধাপ শেষ হলে plan/step-by-step.md আপডেট।

## Product ছবির plan — Cat Litter Mat (2026-12-31)

অবস্থা: **plan মাত্র, ছবি এখনো তোলা হয়নি।** Sample হাতে না পেলে আসল product-এর ছবি তোলা যাবে না, আর AI দিয়ে বানানো product ছবি main image হিসেবে চলবে না (নিচে AI সীমা দেখো)। এই plan-টা listing খসড়ার (team/05-listing.md) সাথে মিলিয়ে লেখা — size/material/রঙ sample যাচাই ছাড়া কোনো ছবিতে সংখ্যা বা দাবি বসবে না।

### Amazon-এর নিয়ম (sourceসহ)
- Main image: pure white background (RGB 255,255,255), product frame-এর প্রায় 85% জুড়ে, পুরো product দেখা যাবে, কোনো text/logo/watermark/props নয় — source: https://sellercentral.amazon.com/help/hub/reference/external/1881
- ছবির size: লম্বা পাশে 500–10,000 pixel; 1,000 pixel বা বেশি হলে zoom চালু হয় — একই source উপরে। আমাদের target: 2,000 × 2,000 pixel, JPEG (অনুমান নয়, plan-এর সিদ্ধান্ত — zoom-এর জন্য নিরাপদ মার্জিন)
- Amazon অন্তত main image-এর বাইরে আরও 6টা ছবি + 1টা video recommend করে — source: https://www.caspa.ai/image-requirements/amazon/ (Seller Central guide-এর সারাংশ, publish-এর আগে Seller Central-এ মিলিয়ে নিতে হবে)
- Secondary ছবিতে text/infographic/lifestyle/size chart চলবে, তবে product-এর আসল রূপ বদলানো যাবে না — source: https://heroimage.si/guides/amazon-listing-images-guide

### ৭টা ছবির slot plan (এক ছবি = একটা প্রশ্নের উত্তর)
1. **Main (hero):** সাদা background-এ পুরো mat, উপর থেকে হালকা কোণে (honeycomb দেখা যায় এমন), কোনো text নয়। বিড়াল/litter box এই ছবিতে নয়।
2. **Benefit infographic:** mat-এর ছবির পাশে 3–4টা ছোট callout — খসড়া লেখা: "Traps litter from paws" / "Pour trapped litter back" / "Waterproof bottom layer" / "Shake out, rinse clean"। কোনো শতাংশ ("95% ধরে") নয় — প্রমাণ নেই।
3. **Lifestyle / in-use:** litter box-এর সামনে mat পাতা, বিড়াল বেরিয়ে আসছে — আসল ঘরের পরিবেশ। Litter box-টা ছবিতে থাকলেও সেটা যে box-এর সাথে বিক্রি হচ্ছে না, তা description-এ স্পষ্ট থাকবে।
4. **Size & scale:** mat-এর উপর মাপের লাইন — আসল মাপ inch + cm দুটোই [sample মেপে বসবে]। পাশে সাধারণ litter box-এর outline থাকলে buyer বুঝবে জায়গা কতটা লাগবে।
5. **Detail close-up:** honeycomb ছিদ্রের কাছ থেকে ছবি + এক কোণা তুলে double layer-এর ভেতরটা দেখানো (litter আটকে থাকা অবস্থায়)।
6. **কীভাবে পরিষ্কার করবে (3 ধাপ):** ① Shake / pour back ② Rinse or wipe ③ Let dry, place back — তিনটা ছোট ছবি এক frame-এ।
7. **What's in the box:** শুধু যা প্যাকেটে থাকবে তাই — 1 x cat litter mat [রঙ sample যাচাইয়ের পর]। Packaging final হলে প্যাকেটসহ, না হলে শুধু mat।

Video (পরে, sample এলে): 15–30 সেকেন্ড — বিড়াল বেরোনো → litter আটকানো → ঢেলে ফেরত দেওয়া। ফোনেই তোলা যাবে, খরচ ০।

### AI ছবির সীমা (কঠোর)
- AI দিয়ে পুরো product বানিয়ে main image দেওয়া যাবে না — main image আসল product-এর realistic ছবি হতে হবে; AI শুধু background সাদা করা, আলো ঠিক করা জাতীয় cleanup-এ চলবে — source: https://heroimage.si/guides/ai-generated-images-amazon-policy
- Secondary ছবিতে AI background/scene চলতে পারে, তবে product-এর রঙ/আকার/মাপ বদলানো যাবে না — একই source উপরে
- ছবিতে photorealistic AI মানুষ থাকলে upload-এর আগে file-এর XMP metadata-তে `contains-synthetic-performer` keyword দিতে হবে — source: https://sellercentral.amazon.com/help/hub/reference/external/1881 । আমাদের plan-এ মানুষই নেই, তাই এই ঝামেলা এড়ানো গেছে।
- অন্য seller-এর ছবি copy/download করে ব্যবহার নয় — copyright ঝুঁকি, listing suppress হতে পারে। Supplier-এর ছবিও অনুমতি ছাড়া নয়; নিজের sample-এর ছবিই নিরাপদ।
- এখন (sample ছাড়া) AI ছবি শুধু নিজেদের বোঝার জন্য mockup হতে পারে — publish-এর জন্য নয়, sbporosh.shop-এও "আসল product" বলে চালানো যাবে না।

### Zero-budget shooting plan (sample এলে, ফোন দিয়ে)
- দিনের আলো, জানালার পাশে; সাদা চাদর/কাগজ background (main image-এর জন্য পরে background pure white RGB 255,255,255 করে নিতে হবে — ফোনের ছবিতে সাদা কাপড় ধূসর আসে)
- Mat সমান করে পেতে, ভাঁজ/কোঁচকানো থাকলে আগে সোজা করে নেওয়া
- প্রতিটা slot-এর জন্য অন্তত 5টা করে shot, সেরাটা বাছাই
- রঙ ঠিক রাখা: কোনো filter নয়, কারণ buyer রঙ মিলিয়ে দেখবে
- ছবি তোলার পর checklist: background সাদা কিনা (corner-এ color picker), product 85% frame জুড়ে কিনা, 2,000px, JPEG, কোনো text/watermark নেই (main-এ), মাপের সংখ্যা আসল মাপের সাথে মিলেছে কিনা

### Sample আসার আগে যা করা যায় (খরচ ০)
- [x] এই slot plan + infographic লেখার খসড়া (আজ হলো)
- [ ] Infographic template-এর layout খসড়া (রঙ brand final হলে — PawNest/SB Paw, team/04-brand.md)
- [ ] Shooting দিনের shot list print/সেভ করে রাখা

পরের ধাপ: Sourcing checklist (queue-র পরের pending)।
