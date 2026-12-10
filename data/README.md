# DeshiCraft — Seed Data & Product Images (`data/`)

স্টুডেন্টদের যেন প্রোডাক্টের ডেটা এবং ছবি খুঁজতে কষ্ট না হয়, সেজন্য প্রতিটি ক্যাটেগরির **১০টি করে মোট ৬০টি প্রোডাক্টের** সম্পূর্ণ তথ্য ও শপ/ক্যাটেগরি ডেটা এখানে গুছিয়ে দেওয়া হয়েছে।

## ফোল্ডার স্ট্রাকচার

```text
data/
├── categories.json       # ৬টি ডাইনামিক ক্যাটেগরি (slug, name, nameBn, origin, coverImage, ...)
├── shops.json            # ৮টি আর্টিসান শপের পূর্ণ তথ্য (owner, location, story, rating, ...)
├── products.json         # ৬০টি প্রোডাক্ট (প্রতি ক্যাটেগরিতে ১০টি করে)
└── images/
    ├── jamdani/          # jamdani-01.jpg ... jamdani-10.jpg
    ├── kantha/           # kantha-01.jpg ... kantha-10.jpg
    ├── pottery/          # pottery-01.jpg ... pottery-10.jpg
    ├── bamboo/           # bamboo-01.jpg ... bamboo-10.jpg
    ├── jute/             # jute-01.jpg ... jute-10.jpg
    └── jewelry/          # jewelry-01.jpg ... jewelry-10.jpg
```

## কী কী টেস্ট কেস ডেটায় সাজানো আছে?

- **ডাইনামিক ক্যাটেগরি (৬টি):** `jamdani`, `kantha`, `pottery`, `bamboo`, `jute`, `jewelry` — প্রতিটিতে ১০টি করে প্রোডাক্ট (`Pagination` টেস্ট করার জন্য যথেষ্ট)।
- **One-of-a-Kind Stock (`stock: 1`):** প্রতি ক্যাটেগরিতে কমপক্ষে ১টি প্রোডাক্ট `stock: 1` রাখা আছে যেন **Parallel Order Prevention (Stock Reservation Lock)** টেস্ট করা যায়।
- **Stock Out (`stock: 0`):** প্রতি ক্যাটেগরির ১০ম প্রোডাক্ট (`*-10`) `stock: 0` রাখা আছে যেন **Stock Out ব্যাজ** এবং কার্ট বাটন ডিজেবল স্টেট টেস্ট করা যায়।
- **Featured / Trending:** `purchaseCount` ও `createdAt` দেওয়া আছে যেন হোম পেজের **Featured / Trending Products** ও সর্টিং সঠিকভাবে কাজ করে।
- **Multi-Facet Filter:** `categorySlug`, `price`, `filterSizes` (`S`, `M`, `L`, `Standard`, `Custom`), `averageRating`, এবং `stock` সব ফিল্টারের সাথে মিল রেখে দেওয়া আছে।

## কীভাবে ব্যবহার করবেন?

1. **ImageKit-এ ইমেজ আপলোড:** `data/images/` থেকে প্রয়োজনীয় প্রোডাক্ট ছবিগুলো আপনার [ImageKit](https://imagekit.io/) অ্যাকাউন্টে আপলোড করুন এবং `products.json`-এর `image` ও `gallery` ফিল্ডে সেই ImageKit URL বসান (অথবা ডেভেলপমেন্টের শুরুতে লোকালি `/public/images/...`-এ কপি করে টেস্ট করতে পারেন)।
2. **MongoDB Atlas-এ Seed:** আপনার Next.js প্রজেক্টে একটি seed স্ক্রিপ্ট লিখে `categories.json`, `shops.json` এবং `products.json` সরাসরি **MongoDB Atlas**-এ ইনসার্ট করে নিতে পারবেন (এসাইনমেন্টের জন্য কমপক্ষে ১০টি প্রোডাক্ট রাখতে হবে; চাইলে সব ৬০টিও ব্যবহার করতে পারবেন)।
