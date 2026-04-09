# Wireshark HTTP Request Capture

This repo is a simple walkthrough of how I used Wireshark to capture and filter HTTP traffic (GET and POST requests) from the demo site [testasp.vulnweb.com](http://testasp.vulnweb.com).  
The site is intentionally vulnerable and is meant for practicing web security testing — perfect for showing how Wireshark reveals what’s happening under the hood.

---

## Why I Did This
I wanted to see exactly what happens when a browser talks to a web server. By filtering for GET and POST requests, you can watch pages being loaded and form data being sent. It’s a great way to understand how insecure sites leak information.

---

## What You’ll Need
- Wireshark installed on your machine
- Admin rights to capture packets
- A test site (I used `testasp.vulnweb.com`)

---

## Steps I Took

1. **Start Wireshark**  
   Open Wireshark and choose your active network interface (Wi‑Fi or Ethernet).

2. **Set the Filter**  
   In the filter bar, type:
   ```wireshark
   http.request.method == "GET" || http.request.method == "POST"
   
   What I Learned
GET = fetching resources (pages, images, etc.)

POST = sending data (like login info)

On insecure sites, sensitive data can appear in plaintext — which is why HTTPS is so important.
