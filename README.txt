ANSARI PLYWOOD WEBSITE - HOSTING GUIDE
======================================
Files:
  index.html   -> poori website (photos andar hi embedded hain)
  robots.txt   -> search engines ke liye

Ye ek static site hai: koi database ya Node/PHP nahi chahiye.
Bas in files ko apne server ke web folder mein daal do.

OPTION 1: cPanel / shared hosting
  1. File Manager > public_html (ya domain ka folder)
  2. index.html aur robots.txt upload karo
  3. https://aapka-domain.com kholo. Done.

OPTION 2: VPS (Ubuntu + Nginx)
  sudo apt install nginx
  sudo mkdir -p /var/www/ansari && sudo cp index.html robots.txt /var/www/ansari/
  /etc/nginx/sites-available/ansari:
     server { listen 80; server_name aapka-domain.com www.aapka-domain.com;
              root /var/www/ansari; index index.html; }
  sudo ln -s /etc/nginx/sites-available/ansari /etc/nginx/sites-enabled/
  sudo nginx -t && sudo systemctl reload nginx
  HTTPS: sudo apt install certbot python3-certbot-nginx && sudo certbot --nginx

IMPORTANT (live karne ke baad):
  - Site ko Google Fonts aur three.js (cdnjs) internet se load karta hai. Server par blocking mat lagana.
  - Chatbot: claude.ai ke bahar simple keyword mode mein chalega (product suggest karega, price/stock nahi banata).
    Real AI chahiye to alag backend + API key lagegi (key kabhi index.html mein mat daalna).
  - Product list index.html ke andar RAW naam ke variable mein hai. Naye products wahin line add karke badal sakte ho.
  - WhatsApp number index.html mein PH = '919569102199' hai.
  - Product links #/p/naam format mein hain (single page). Google par har product alag rank nahi karega;
    uske liye Phase 2 (Next.js) chahiye.
  - Domain ke baad Google Business Profile mein website link zaroor daalo.
