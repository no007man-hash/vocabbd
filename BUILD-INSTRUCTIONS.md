# Wordfile → APK (GitHub দিয়ে অটো-বিল্ড)

আমার sandbox-এ Android SDK নেই, তাই আমি নিজে থেকে সরাসরি .apk কম্পাইল করতে পারি না।
কিন্তু এই প্রজেক্টে একটা **GitHub Actions workflow** যোগ করে দিয়েছি — GitHub-এর নিজের সার্ভারে
Android SDK আগে থেকেই থাকে, তাই push করলেই ওরা তোমার জন্য APK বানিয়ে দেবে, কোনো
Android Studio ইনস্টল করা ছাড়াই।

## ধাপ ১: GitHub repo তৈরি করো
1. github.com-এ লগইন করে **New repository** বানাও (নাম যা খুশি, যেমন `wordfile`)
2. Public বা Private — দুটোই কাজ করবে

## ধাপ ২: এই ফোল্ডারের সব ফাইল push করো
টার্মিনাল/গিট থেকে (এই zip extract করার পর সেই ফোল্ডারে গিয়ে):
```
git init
git add .
git commit -m "Wordfile Android project"
git branch -M main
git remote add origin https://github.com/<তোমার-ইউজারনেম>/<repo-নাম>.git
git push -u origin main
```
(অথবা GitHub ওয়েবসাইটের "uploading an existing file" ফিচার দিয়েও ড্র্যাগ-ড্রপ করে আপলোড করা যায়,
কিন্তু ফোল্ডার স্ট্রাকচার ঠিক রাখতে command line/GitHub Desktop ব্যবহার করাই সহজ।)

## ধাপ ৩: বিল্ড হওয়া পর্যন্ত অপেক্ষা করো
1. GitHub repo-তে গিয়ে **Actions** ট্যাবে ক্লিক করো
2. "Build Wordfile APK" workflow রান হচ্ছে দেখতে পাবে (৩-৫ মিনিট লাগে)
3. সবুজ ✔ চিহ্ন আসলে সেই run-এ ক্লিক করো

## ধাপ ৪: APK ডাউনলোড করো
সেই workflow run পেজের নিচে **Artifacts** সেকশনে `wordfile-debug-apk` নামে একটা zip পাবে —
ওটা ডাউনলোড করে extract করলেই `app-debug.apk` পাবে। ফোনে কপি করে ইনস্টল করো
(Settings → "Install unknown apps" allow করতে হতে পারে)।

## পরে আপডেট করতে চাইলে
`www/index.html` ফাইলটা এডিট করে আবার `git push` করলেই নতুন APK অটো-বিল্ড হয়ে যাবে।

## Play Store-এ পাবলিশ করতে (ভবিষ্যতে)
ডিবাগ APK শুধু নিজের ফোনে টেস্টের জন্য। Play Store-এর জন্য signed release build লাগবে,
যেটা Android Studio-তে "Generate Signed Bundle/APK" দিয়ে করতে হয় (keystore বানিয়ে)।

App ID: `com.wordfile.app` · App name: Wordfile
