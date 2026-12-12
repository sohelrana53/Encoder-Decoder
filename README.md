# Encoder-Decoder
A beginner-friendly guide and cheat sheet for Encoding, Decoding (Base64, Hex, Binary, URL, ROT13), Hashing, and CyberChef.
# Complete Encoder, Decoder & Hashing Guide

যেকোনো টেক্সটকে বিভিন্ন মাধ্যমে এনকোড (Encode), ডিকোড (Decode) এবং হ্যাশ (Hash) করার সহজ ও পূর্ণাঙ্গ নোটবুক। 

> **উদাহরণের টেক্সট:** `Hi Im SOHEL RANA`

---

## এনকোডিং, ডিকোডিং ও হ্যাশিং কী? (সংক্ষেপে)
* **Encoding (এনকোডিং):** ডেটাকে এক ফরম্যাট থেকে অন্য ফরম্যাটে রূপান্তর করা, যাতে তা নিরাপদে ট্রান্সফার বা সংরক্ষণ করা যায়। এটি কোনো গোপন পাসওয়ার্ড নয়, যে কেউ এটিকে আবার আসল লেখায় ফিরিয়ে আনতে পারে।
* **Decoding (ডিকোডিং):** এনকোড করা ডেটাকে আবার আগের অবস্থায় বা মানুষের পড়ার উপযোগী টেক্সটে ফিরিয়ে আনা।
* **Hashing (হ্যাশিং):** এটি একমুখী (One-way) প্রক্রিয়া। টেক্সট থেকে একটি নির্দিষ্ট দৈর্ঘ্যের কোড তৈরি হয়, যাকে আর ডিকোড করে আসল টেক্সটে ফেরত আনা যায় না।

---

## 1. Base64 এনকোডিং ও ডিকোডিং

### i. Linux Terminal (Bash)
* **Encode (এনকোড):**
  ```bash
  echo -n 'Hi Im SOHEL RANA' | base64
  # Output: SGkgSW0gU09IRUwgUkFOQQ==
  ```
* **Decode (ডিকোড):**
  ```bash
  echo 'SGkgSW0gU09IRUwgUkFOQQ==' | base64 -d
  # Output: Hi Im SOHEL RANA
  ```

### ii. Python
```python
import base64

# Encode
encoded = base64.b64encode(b'Hi Im SOHEL RANA').decode('utf-8')
print("Encoded:", encoded)  # SGkgSW0gU09IRUwgUkFOQQ==

# Decode
decoded = base64.b64decode('SGkgSW0gU09IRUwgUkFOQQ==').decode('utf-8')
print("Decoded:", decoded)  # Hi Im SOHEL RANA
```

---

## 2. Hex (Hexadecimal) এনকোডিং ও ডিকোডিং (Linux)
* **Encode:**
  ```bash
  echo -n 'Hi Im SOHEL RANA' | xxd -p
  # Output: 486920496d20534f48454c2052414e41
  ```
* **Decode:**
  ```bash
  echo '486920496d20534f48454c2052414e41' | xxd -r -p
  # Output: Hi Im SOHEL RANA
  ```

---

## 3. Binary (বাইনারি ০ এবং ১) রূপান্তর (Python)
* **Text থেকে Binary (Encode):**
  ```bash
  python3 -c "print(' '.join(format(ord(c), '08b') for c in 'Hi Im SOHEL RANA'))"
  # Output: 01001000 01101001 00100000 01001001 01101101 00100000 01010011 01001111 01001000 01000101 01001100 00100000 01010010 01000001 01001110 01000001
  ```
* **Binary থেকে Text (Decode):**
  ```bash
  python3 -c "b='01001000 01101001'; print(''.join(chr(int(x, 2)) for x in b.split()))"
  # Output: Hi
  ```

---

## 4. ASCII কোড রূপান্তর (Python)
* **Text থেকে ASCII ভ্যালু:**
  ```bash
  python3 -c "print([ord(c) for c in 'SOHEL'])"
  # Output: [83, 79, 72, 69, 76]
  ```
* **ASCII ভ্যালু থেকে Text:**
  ```bash
  python3 -c "print(''.join(chr(i) for i in [83, 79, 72, 69, 76]))"
  # Output: SOHEL
  ```

---

## 5. URL এনকোডিং ও ডিকোডিং (Python)
* **Encode:**
  ```bash
  python3 -c "import urllib.parse; print(urllib.parse.quote('Hi Im SOHEL RANA'))"
  # Output: Hi%20Im%20SOHEL%20RANA
  ```
* **Decode:**
  ```bash
  python3 -c "import urllib.parse; print(urllib.parse.unquote('Hi%20Im%20SOHEL%20RANA'))"
  # Output: Hi Im SOHEL RANA
  ```

---

## 6. ROT13 এনকোডিং ও ডিকোডিং (Linux)
* **Encode / Decode (দুটির জন্যই একই কমান্ড):**
  ```bash
  echo 'Hi Im SOHEL RANA' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  # Output: Uv Vz FBURY ENAN
  ```

---

## 7. Hashing (MD5 ও SHA256 - Linux Terminal)
*(মনে রাখবেন: হ্যাশ শুধু তৈরি করা যায়, ডিকোড করা যায় না)*

* **MD5 Hash:**
  ```bash
  echo -n 'Hi Im SOHEL RANA' | md5sum
  # Output: 3b89a67827d0377e5b4b138789524089
  ```
* **SHA256 Hash:**
  ```bash
  echo -n 'Hi Im SOHEL RANA' | sha256sum
  # Output: a818b0744e392a25d05a8e27c11c487c079372588c99614a0c358478a22f32f2
  ```

---

## 8. CyberChef ব্যবহার করে এনকোড ও ডিকোড করার নিয়ম (কোনো কোড ছাড়াই)

সাইবার সিকিউরিটি এবং শিক্ষার্থীদের জন্য সবচেয়ে সহজ ও জনপ্রিয় অনলাইন টুল হলো **CyberChef**। 

* **ওয়েবসাইট লিংক:** [gchq.github.io/CyberChef](https://github.io)

### ধাপ 1: এনকোড (Encode) করার নিয়ম
1. ওয়েবসাইটে ঢোকার পর ডান পাশের **Input** বক্সে আপনার টেক্সট লিখুন (যেমন: `Hi Im SOHEL RANA`)।
2. বাম পাশের **Operations** সার্চ বক্সে গিয়ে আপনি যেভাবে এনকোড করতে চান তা লিখুন (যেমন: `To Base64` বা `To Hex` বা `To Binary`)।
3. অপারেশনটি মাউস দিয়ে টেনে মাঝখানের **Recipe** বক্সে ছেড়ে দিন।
4. সাথে সাথেই নিচের **Output** বক্সে এনকোড করা ফলাফল দেখতে পাবেন।

### ধাপ 2: ডিকোড (Decode) করার নিয়ম
1. ডান পাশের **Input** বক্সে এনকোড করা লেখাটি পেস্ট করুন (যেমন: `SGkgSW0gU09IRUwgUkFOQQ==`)।
2. বাম পাশের **Operations** সার্চ বক্সে লিখুন `From Base64` (অথবা যে ফরম্যাটে আছে সেটি, যেমন `From Hex`) এবং টেনে মাঝখানের **Recipe** বক্সে ছেড়ে দিন।
3. নিচের **Output** বক্সে আসল লেখাটি (`Hi Im SOHEL RANA`) চলে আসবে।

> **প্রো টিপস (Magic Tool):** কোনো লেখা কী ফরম্যাটে এনকোড করা আছে তা বুঝতে না পারলে CyberChef-এর **Input** বক্সে লেখাটি পেস্ট করার পর **Output** বক্সের ওপরে থাকা ছোট্ট **জাদুর কাঠি (Magic Icon)**-তে ক্লিক করুন। এটি নিজে থেকেই বুঝতে পারবে লেখাটি কীসে এনকোড করা এবং ডিকোড করে দেখাবে!
