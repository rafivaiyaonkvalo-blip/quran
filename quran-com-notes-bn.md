# Quran.com দেখে নোট — আমাদের অ্যাপে যা নেওয়া হলো, যা হলো না

তারিখ: ২২ ডিসেম্বর ২০২৬। শুধু public পেজ ও documented API দেখা হয়েছে; কোনো code, text, ছবি বা asset কপি করা হয়নি। আমাদের সব code নিজস্ব; কুরআনের পাঠ শুধু API থেকে আসে, হাতে লেখা হয়নি।

## Quran.com-এ যা যা আছে (public পেজ থেকে)
- সূরা/আয়াত ছাড়াও পারা (juz), মুসহাফ পৃষ্ঠা, হিজব, রুকু, মানযিল অনুযায়ী পড়া; আয়াতের metadata-তে পারা/পৃষ্ঠা/হিজব/রুকু/সিজদা চিহ্ন।
- পড়ার ধরন: অনুবাদসহ আয়াতভিত্তিক, শুধু আরবি (reading), মুসহাফ পৃষ্ঠা; শব্দে শব্দে অর্থ ও উচ্চারণ, শব্দে ক্লিকে শব্দের অডিও।
- একাধিক অনুবাদ একসাথে, তাফসীর বেছে নেওয়া, সূরার পরিচিতি (surah info)।
- অনেক ক্বারী, আয়াত/সূরা তিলাওয়াত, গতি বদল, আয়াত বা পরিসর বারবার (repeat) শোনা, চলমান আয়াত highlight ও auto-scroll।
- আয়াত খোঁজা (search), দ্রুত যাওয়া (যেমন 2:255)।
- বুকমার্ক, সংগ্রহ (collections), নিজের নোট, শেষ পড়া, এলোমেলো/দৈনিক আয়াত।
- সেটিংস: light/dark/sepia, আরবি ও অনুবাদের হরফের আকার, পছন্দ মনে রাখা।
- অ্যাকাউন্ট-ভিত্তিক: Quran ID দিয়ে sync, QuranReflect-এ reflections/lessons, learning plans, topics/explore, reading goals/streak, highlights sync।

উৎস: https://quran.com/en/product-updates · https://quran.com/explore · https://api-docs.quran.foundation/docs/sdk/javascript/verses/ · https://api-docs.quran.foundation/docs/sdk/javascript/audio/ · https://api-docs.quran.foundation/docs/sdk/javascript/resources/

## আমাদের অ্যাপে যোগ করা হলো
- নেভিগেশন ট্যাব: সূরা, পারা (১–৩০), মুসহাফ পৃষ্ঠা (১–৬০৪), হিজব (১–৬০), রুকু (১–৫৫৮), মানযিল (১–৭) — `verses/by_{chapter,juz,page,hizb,ruku,manzil}`।
- পড়ার ধরন: অনুবাদসহ / শুধু আরবি / মুসহাফ পৃষ্ঠা (পৃষ্ঠা অনুযায়ী ভাগ, আয়াত-শেষ চিহ্নসহ; হুবহু ছাপা মুসহাফের লাইন-বিন্যাস নয়)।
- একসাথে একাধিক বাংলা অনুবাদ (৪টির যেকোনো কয়েকটি), ৪টি বাংলা তাফসীর, সূরার পরিচিতি (`chapters/{id}/info`, উৎসসহ)।
- ক্বারী বেছে নেওয়া (`resources/recitations` থেকে তালিকা), শুরু থেকে/আয়াত থেকে/পরিসর ধরে শোনা, পুনরাবৃত্তি (১–১০/অসীম), গতি (০.৭৫–১.৫×), চলমান আয়াত highlight + auto-scroll, থামানো।
- আয়াত খোঁজা (`search` API), 2:255 লিখে সরাসরি যাওয়া, এলোমেলো আয়াত (`verses/random`)।
- বুকমার্ক সংগ্রহ অনুযায়ী সাজানো, প্রতি আয়াতে নিজের নোট, শেষ পড়া — সব `localStorage`-এ (এই ডিভাইসেই থাকে)।
- সেটিংস মনে রাখা: light/dark/sepia, আরবি ও অনুবাদের হরফ, পড়ার ধরন, শব্দে শব্দে, অনুবাদ, তাফসীর, ক্বারী, পুনরাবৃত্তি, গতি।
- আয়াতের কাজ: শোনা, বারবার শোনা, তাফসীর, বুকমার্ক, নোট, কপি, শেয়ার, Corpus ব্যাকরণ লিঙ্ক, Quran.com লিঙ্ক; আয়াতের পারা/পৃষ্ঠা/হিজব/রুকু/সিজদা তথ্য।

## যা করা গেল না, কেন
- **Quran ID sync, reflections, lessons, learning plans, goals/streak:** অ্যাকাউন্ট/login ও User API অনুমতি লাগে; GitHub Pages-এর স্থির (static) সাইটে secret রাখা যায় না। তাই বুকমার্ক/নোট/সেটিংস স্থানীয়ভাবে রাখা হয়েছে।
- **হুবহু মুসহাফ লাইন-বিন্যাস, tajweed রঙ, IndoPak/Warsh লিপি:** বিশেষ font/glyph data ও শর্ত লাগে; আমরা পৃষ্ঠা অনুযায়ী উসমানী পাঠ দেখাই, ছাপা পৃষ্ঠার হুবহু রূপ দাবি করি না।
- **Topics/explore তালিকা:** পরিষ্কার public topics API পাওয়া যায়নি; নিজে বানানো বিষয়-তালিকা ভুল আয়াত-মিলের ঝুঁকি রাখে বলে যোগ করা হয়নি।
- **অফলাইন পাঠ/অডিও ডাউনলোড:** API content স্থায়ীভাবে জমিয়ে রাখার শর্ত আছে; তাই পাঠ প্রতিবার API থেকে আসে, ইন্টারনেট ছাড়া চলবে না।
- **নতুন Quran Foundation Content API (OAuth):** backend-এ `client_secret` লাগে, browser-এ রাখা যাবে না। এখনকার public v4 API (`api.quran.com/api/v4`) ব্যবহার হচ্ছে; বড় আকারে ব্যবহারের আগে Quran Foundation-এর শর্ত দেখে backend proxy-তে যাওয়া উচিত।

## যাচাই (২২ ডিসেম্বর ২০২৬)
সব endpoint HTTP 200: `chapters`, `verses/by_chapter|by_juz|by_page|by_hizb|by_ruku|by_manzil|by_key`, `verses/random`, `search`, `resources/recitations|translations|tafsirs`, `recitations/{id}/by_{chapter,juz,page,hizb,ruku,manzil}`, `tafsirs/{id}/by_ayah`, `chapters/{id}/info`, `juzs|hizbs|rukus|manzils`। JS `node --check` পাস, স্থানীয় সার্ভারে পেজ 200।

## লেআউট হালনাগাদ (2026-12-22)
Quran.com-এর মতো কার্যকরী বিন্যাস অনুসরণ করে নিজস্ব কোডে পুনর্সাজানো হয়েছে: সরু হেডার, বাম নেভিগেশন (সূরা/পারা/পৃষ্ঠা/হিজব/রুকু/মানযিল/খোঁজ/বুকমার্ক), মাঝে পাঠক কলাম, ডান সেটিংস প্যানেল, নিচে স্থির অডিও বার; মোবাইলে প্যানেল দুটি স্লাইড-ইন। হুবহু ক্লোন নয় — লোগো, সম্পদ, কোড বা কপিরাইট লেখা নেওয়া হয়নি।

## A–Z মিলিয়ে দেখা (2026-12-22, দ্বিতীয় দফা)
আগে বাদ ছিল, এখন যোগ: হোম/দৈনিক আয়াত/চালিয়ে যান/সাম্প্রতিক/স্থানীয় streak, সব অনুবাদ ও সব তাফসীরের তালিকা, উসমানী/ইমলায়ী/ইন্দোপাক লিপি, শব্দের অর্থ-উচ্চারণ বাছাই, আরবি/অনুবাদ লুকানো, বিসমিল্লাহ শিরোনাম, আয়াত-তালিকা ও ইতিহাস ট্যাব, রঙিন হাইলাইট, রপ্তানি-আমদানি, খোঁজের pagination, hash routing, পুরো সূরার অডিও, প্লেয়ার নিয়ন্ত্রণ, পুনরাবৃত্তির বিরতি, কীবোর্ড শর্টকাট, HTML sanitize।
এখনো অনিবার্য পার্থক্য: Quran ID sync/reflections/lessons/plans (login+secret), হুবহু মুসহাফ লাইন ও tajweed রঙ/Warsh (বিশেষ glyph/font শর্ত), topics তালিকা (public API নেই), অফলাইন ডাউনলোড (content শর্ত), শব্দ-স্তরের অডিও timing highlight (timing data এই API-তে নেই), হুবহু ডিজাইন/লোগো/কোড (কপিরাইট — নিজস্ব কোডে কাছাকাছি কার্যকরী বিন্যাসই করা হয়েছে)।
যাচাই: JS node --check পাস, duplicate id নেই, সব $() ref-এর id আছে, স্থানীয় সার্ভার 200; নতুন endpoint (resources/translations, resources/tafsirs, verses/by_key/1:1, chapter_recitations, search page=2, text_imlaei/text_indopak field) যাচাই করা হয়েছে।
