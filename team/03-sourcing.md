# Sourcing Agent

কাজ: Alibaba/1688 manufacturer খোঁজা, MOQ/দাম তুলনা, negotiation draft

নিয়ম: টাকা খরচ নয়, password নয়, প্রমাণসহ Bangla report, ধাপ শেষ হলে plan/step-by-step.md আপডেট।

## Litter Mat Supplier খোঁজার Checklist (2027-01-01)

অবস্থা: **শুধু checklist তৈরি। কোনো supplier-কে যোগাযোগ করা হয়নি, কোনো account খোলা হয়নি, কোনো টাকা খরচ হয়নি।** যোগাযোগ/sample order সৌরভের অনুমতি ও টাকা ছাড়া নয় (queue-তে sample blocked-needs-sourav আছে)।

### ১) যোগাযোগের আগে নিজের spec sheet ঠিক করা
Supplier-এর catalogue-এর কথায় নয়, নিজের লেখা spec দিয়ে সবাইকে একই প্রশ্ন করতে হবে — তাহলে উত্তরগুলো তুলনা করা যায়। সাধারণ ধারণা হিসেবে বাজারের double-layer litter mat-গুলো EVA foam-এর হয়, উপরে honeycomb ছিদ্র, নিচে waterproof স্তর, আর প্রচলিত মাপের মধ্যে 40×50, 45×60, 55×75, 60×90 cm দেখা যায় — এগুলো উদাহরণ মাত্র, আমাদের final মাপ নয় (source: https://furritory.com/product/honeycomb-cat-litter-mat/ এবং https://catsmeaw.com/product/cat-litter-mat/)।
- [ ] কোন মাপ চাই (cm + inch দুটোই) — একটা মাপ, নাকি দুটো variant?
- [ ] Material: EVA foam কিনা, পুরুত্ব (thickness) কত mm, দুই স্তর কীভাবে জোড়া (সেলাই/velcro/আঠা, এক পাশ খোলা কিনা)
- [ ] Honeycomb ছিদ্রের মাপ — সাধারণ litter granule পড়বে, কিন্তু পা আটকাবে না
- [ ] রঙ: একটাই রঙ দিয়ে শুরু (listing খসড়ায় gray ধরা আছে, final নয়)
- [ ] Logo/brand ছাপা লাগবে কিনা, কোথায় (brand নাম final না হলে logo-র সিদ্ধান্তও পরে)
- [ ] Packaging: ভাঁজ করে নাকি roll করে — ভাঁজে দাগ (crease) থেকে যায় কিনা sample-এ যাচাই করতে হবে

### ২) Supplier shortlist-এর filter (Alibaba ধরে)
- [ ] Verified Supplier badge আছে কিনা, আর badge খুলে দেখা আসলে কী যাচাই হয়েছে — badge মানেই মানের গ্যারান্টি নয়, sample/inspection-ই আসল প্রমাণ (source: https://amazonfba.org/blog/product-research/amazon-fba-supplier-guide-for-beginners)
- [ ] Trade Assurance চালু আছে কিনা — platform-এর ভেতরে payment করলে শর্ত অনুযায়ী সুরক্ষা থাকে; প্রথম order-এ platform-এর বাইরে টাকা পাঠানো যাবে না (source: উপরের একই guide)
- [ ] Factory নাকি trading company — factory-তে উৎপাদনে নিয়ন্ত্রণ বেশি, trading company-তে দাম বেশি হতে পারে (source: উপরের একই guide)
- [ ] কত বছর ধরে active, response rate/time কেমন
- [ ] একই spec দিয়ে একাধিক supplier-কে একই প্রশ্ন পাঠানো (সংখ্যা সৌরভ ঠিক করবে, যোগাযোগের সময়)

### ৩) প্রতিটা supplier-কে একই প্রশ্ন (RFQ checklist)
- [ ] MOQ কত? MOQ-এর কমে প্রথম order হয় কিনা (listed MOQ আলোচনার শুরু, শেষ কথা নয় — source: https://amazonfba.org/blog/product-research/amazon-fba-supplier-guide-for-beginners)
- [ ] দাম/unit তিন ধাপে: 100 / 300 / 500 unit-এ (100–300 আমাদের finance খসড়ার অনুমান ধাপ, team/07-finance.md; 500 তুলনার জন্য)
- [ ] দামের মধ্যে কী কী ধরা আছে, কী আলাদা খরচ (packaging, logo, label)
- [ ] Sample: দাম, shipping খরচ, কত দিনে পৌঁছাবে, tracking থাকবে কিনা; bulk order করলে sample-এর টাকা ফেরত/বাদ যায় কিনা
- [ ] Production lead time কত দিন (order থেকে পাঠানো পর্যন্ত)
- [ ] এক unit-এর ওজন + packaged মাপ; এক carton-এ কয়টা, carton-এর মাপ/ওজন — FBA fee ও shipping হিসাবের জন্য জরুরি
- [ ] Customization: মাপ/রঙ/logo বদলালে MOQ ও দাম কত বদলায়
- [ ] Certificate/test report আছে কিনা এই product-এর জন্য — থাকলে copy চাওয়া; "BPA-free/non-toxic" জাতীয় দাবি প্রমাণ ছাড়া listing-এ বসবে না
- [ ] Payment terms: deposit কত %, বাকি কখন; Trade Assurance-এর ভেতরে payment হবে কিনা
- [ ] Defect/ভুল product গেলে সমাধান কী — লিখিতভাবে

### ৪) Packaging / FBA prep প্রশ্ন
Amazon-এর নিয়ম অনুযায়ী poly bag হলে: স্বচ্ছ, কমপক্ষে 1.5 mil পুরু, পুরো seal করা, product-এর বাইরে 3 inch-এর বেশি নয়, মুখ 5 inch বা বেশি হলে suffocation warning, আর barcode bag না খুলেই scan হতে হবে (source: https://marketplaceprep.com/amazon-fba-poly-bag-requirements — Seller Central-এর আসল নিয়মই final, shipment-এর আগে মিলিয়ে নিতে হবে)।
- [ ] Supplier FBA-ready packaging (poly bag + warning + label জায়গা) করে দিতে পারে কিনা, খরচ কত
- [ ] Barcode/FNSKU label কে লাগাবে — supplier, নাকি prep-এ আলাদা (label-এর তথ্য seller account ছাড়া আসবে না)
- [ ] ভাঁজ করা অবস্থায় crease কত দিনে মিলায় — sample test-এ দেখতে হবে

### ৫) Sample এলে যাচাই (listing checklist-এর সাথে মিলিয়ে)
- [ ] আসল মাপ/ওজন/পুরুত্ব নিজে মেপে spec-এর সাথে মেলানো
- [ ] Litter ঢেলে test: ছিদ্র দিয়ে পড়ে কিনা, ফেরত ঢালা সহজ কিনা
- [ ] পানি ঢেলে waterproof test, মেঝেতে পিছলায় কিনা
- [ ] গন্ধ, সেলাই/জোড়ার মান, ধোয়ার পর আকার/রঙ বদলায় কিনা
- [ ] ছবির plan (team/06-images.md) অনুযায়ী ছবি তোলা যায় কিনা

### ৬) Red flag — দেখলেই বাদ
- [ ] Platform-এর বাইরে payment চাওয়া, বা তাড়াহুড়া করে deposit চাওয়া
- [ ] Sample পাঠাতে রাজি নয়, বা spec-এর প্রশ্নের উত্তর এড়িয়ে যাওয়া
- [ ] দাম অস্বাভাবিক কম কিন্তু ওজন/মাপ/carton তথ্য দিতে না পারা
- [ ] অন্য brand-এর logo/product-এর ছবি নিজের বলে চালানো

### ৭) তুলনার টেবিল (quote এলে পূরণ হবে — এখন খালি)
| Supplier | Factory/Trading | Verified/Trade Assurance | MOQ | দাম 100/300/500 | Sample খরচ+দিন | Lead time | Unit ওজন | Carton তথ্য | নোট |
|---|---|---|---|---|---|---|---|---|---|
| (খালি) | | | | | | | | | |

### ৮) যোগাযোগের খসড়া বার্তা (পাঠানো হয়নি — সৌরভের অনুমতির পর, তার account থেকে)
```
Hello, I am looking to source a double-layer cat litter mat (EVA foam, honeycomb top layer, waterproof bottom layer) for Amazon FBA.
Please quote for sizes 45x60 cm and 55x75 cm, grey color:
1. MOQ, and unit price at 100 / 300 / 500 units
2. Material thickness, unit weight, and packaged size
3. Sample cost + shipping cost and delivery time
4. Production lead time
5. Packaging options (poly bag with suffocation warning, FBA-ready) and cost
6. Carton quantity, size and weight
7. Payment terms through Trade Assurance
8. Any certificates or test reports for this product
Thank you.
```
নোট: মাপ দুটো উদাহরণ হিসেবে ধরা — পাঠানোর আগে সৌরভ final মাপ/রঙ ঠিক করবে।

পরের ধাপ: Brand trademark search checklist (queue-র পরের pending)।
