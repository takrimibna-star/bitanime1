BitAnime.pro — WebView Website Package
Version: v149.2 | Build: 174

এই প্যাকেজটি একটি static website bundle। index.html-ই মূল entry page।

ANDROID WEBVIEW-তে ব্যবহার:
1. ZIP extract করুন।
2. Android project-এ নিচের folder তৈরি/ব্যবহার করুন:
   app/src/main/assets/public/
3. এই ZIP-এর সব ফাইল ও folder ওই public folder-এ copy করুন।
4. WebView-এ URL লোড করুন:
   file:///android_asset/public/index.html

HOSTING-এ ব্যবহার:
- ZIP extract করে সব ফাইল একই website root-এ upload করুন।
- index.html হবে homepage।

গুরুত্বপূর্ণ:
- HTML, CSS এবং JavaScript একসঙ্গে index.html-এ আছে; আলাদা npm/build step নেই।
- AniList, Jikan/MAL, anime image/trailer ও Google Fonts-এর মতো remote service ব্যবহারের জন্য internet connection লাগবে।
- এই package website/front-end files। Android native player, native file picker, native video cache বা native bridge নিজে থেকে এতে অন্তর্ভুক্ত নয়; সেগুলোর জন্য Android app-এর BitAnimeAndroid bridge implementation প্রয়োজন।
- Secure hosted HTTPS origin সাধারণ browser website-এর জন্য সুপারিশ করা হয়। Android WebView local file origin-এ কিছু cross-origin API call Android app-এর native bridge implementation-এর উপর নির্ভর করতে পারে।


নতুন v149.2 Trailer আচরণ:
- শুধু গত ৩ Dhaka calendar day-এ YouTube-এ প্রকাশিত official/verified anime trailer দেখানো হবে।
- Today, Yesterday, 2 Days, 3 Days আলাদা tab।
- পুরোনো, তারিখবিহীন, hardcoded trailer, viral OP/clip ও Endless Feed এই তালিকায় দেখানো হবে না।
- কোনো দিনের নতুন trailer না থাকলে খালি state message দেখাবে; পুরোনো ভিডিও দিয়ে তালিকা পূরণ করবে না।
- আপলোডের সময় ও official channel status পেতে public Invidious API instance প্রয়োজন; internet/API unavailable হলে কোনো পুরোনো trailer দেখানো হবে না।
