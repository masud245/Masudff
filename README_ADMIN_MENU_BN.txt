MASUDFF ADMIN MENU UPDATE

1. My Account মেনুতে Admin Panel লিংক যোগ করা হয়েছে।
2. শুধু masudbd10k@gmail.com এবং verified Firebase Google account-এ লিংকটি দেখা যাবে।
3. লিংকটি https://www.masudff.com/admin এ যায়।
4. Vercel rewrite /admin কে admin.html-এ পাঠায়।
5. admin.html-এ আলাদা Firebase Google authentication আছে; নির্ধারিত verified admin Gmail ছাড়া dashboard খোলা যাবে না।
6. Admin CMS-এর পরিবর্তন Firestore siteConfig/main এবং siteImages collection-এ সংরক্ষিত হয়।
7. Admin URL-এ noindex headers এবং robots.txt restriction দেওয়া হয়েছে। এগুলো Google indexing কমায়, কিন্তু URL-কে গোপন বা নিরাপত্তার বিকল্প করে না।
8. Favicon files যোগ করা হয়েছে।

গুরুত্বপূর্ণ: Firebase Firestore Rules অবশ্যই এমন হতে হবে যাতে siteConfig এবং siteImages-এ write শুধু নির্ধারিত Admin UID/email-কে অনুমতি দেয়। Client-side email check একা যথেষ্ট নিরাপত্তা নয়।
