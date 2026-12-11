MASUD FF – ADMIN GMAIL & FIRESTORE SECURITY

Admin Gmail: masudbd10k@gmail.com
Admin access: Firebase Authentication-এর এই Gmail দিয়ে Login এবং emailVerified=true হলেই admin panel access হবে। App code-এ email lowercase normalization করা আছে; Firestore rules-এও verified email check আছে।

গুরুত্বপূর্ণ: users/{uid} ডকুমেন্টে role='admin' লিখে দিলেই Admin করা হয়নি—এটি নিরাপদ নয়। Admin নির্ধারণ করা হয় Firebase Auth token-এর email ও email_verified দিয়ে। সাধারণ registration role='user' থাকে।

Firestore Rules publish করতে: Firebase Console > Firestore Database > Rules > এই ZIP-এর firestore.rules-এর সম্পূর্ণ লেখা Paste > Publish।

এই প্যাকেজের মূল সাইট ফাইলগুলো রাখা হয়েছে; Admin Gmail ও Firestore rules-এর নির্দেশনা README-তে স্পষ্ট করা হয়েছে।


আপডেট: Admin Panel থেকে GitHub/FFX-G সংক্রান্ত Warning ও GitHub reconnect UI সরানো হয়েছে। Admin Panel-এর Site Editor Firebase Firestore (siteConfig/main এবং siteImages) ব্যবহার করে পরিবর্তন সংরক্ষণ করে; GitHub token প্রয়োজন নেই।
