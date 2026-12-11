অ্যাডমিন লগইন: Google দিয়ে। শুধু masudbd10k@gmail.com (verified) অ্যাডমিন হবে। আলাদা পাসওয়ার্ড বা admins collection লাগবে না।
Firestore Rules Publish করুন (firestore.rules)। Authentication > Google চালু এবং Authorized domains-এ আপনার ডোমেইন থাকতে হবে।

---- ব্যাকএন্ড ছাড়া অ্যাডমিন (Firebase) ----
- আপনার আগের ব্যানার, ছবি ও লেখা index.html-এ যেমন ছিল তেমনই আছে। কিছু মোছা হয়নি। অ্যাডমিন থেকে সেভ করা বদল Firestore-এ থাকে এবং সাইট খোলার সময় ওপরে বসে। "Default" চাপলে আগের অবস্থায় ফেরে।
- নতুন ফাইল: cms.js, cms-apply.js (সাইটে বদল প্রয়োগ)। admin.html এখন /api/admin ছাড়া সরাসরি Firebase ব্যবহার করে।
- Firestore Rules আবার Publish করুন (siteConfig ও siteImages যোগ হয়েছে)।
- ছবির সীমা: প্রায় ৭০০KB। এর বেশি হলে JPG বা ছোট ছবি দিন।
- অপরিবর্তিত: UID Checker আগের বাইরের সার্ভিসেই চলছে।
- পরীক্ষা হয়নি: আমি লাইভ Firebase বা ব্রাউজারে চালাতে পারিনি। প্রথমে একটি ছোট বদল (যেমন সাইটের নাম) সেভ করে সাইট রিফ্রেশ করে দেখুন।
