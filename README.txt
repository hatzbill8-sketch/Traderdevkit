traderdevkit website files
==========================
index.html      Landing page (with live Support Bot)
login.html      Log in, sign up, forgot password, choose new password (with Support Bot)
success.html    Shown after sign-up, email confirmation, password reset (with Support Bot)
dashboard.html  The trading screen (requires login, or ?guest=1)
                - Live Deriv synthetic prices via WebSocket
                - Line / Candles chart
                - Rise/Fall, Higher/Lower, Even/Odd
                - Practice balance ($10,000) saved via Supabase
                - Manual M-Pesa deposit (0781556135, min KSh 1,300)
                  with automatic KES -> USD calculation
                - Floating AI bot + Live Support Bot
style.css       Shared styles
config.js       Your Supabase URL and publishable key (edit this one)
auth.js         Shared sign-in helper
trading.js      Live prices, chart and trading logic
supabase-setup.sql  Run once in the Supabase SQL Editor

Extra setup:
- Firebase Realtime Database (already connected in dashboard.html)
  stores manual M-Pesa pending deposits under:
  /pendingDeposits/{pushId}
  -> { uid, name, email, amountKSH, amountUSD, rate, status, date }

- Manual M-Pesa number: 0781556135
- Minimum deposit: KSh 1,300 (≈ $10 USD)
- USD is calculated live from the KES amount using open.er-api.com
  (fallback rate: 1 USD = 130 KES)

Keep all files together in one folder, then upload the folder to a host
(for example Cloudflare Pages or Netlify Drop).

In Supabase > Authentication > URL Configuration:
- Set Site URL to your live address
- Add <your address>/success.html and <your address>/login.html as Redirect URLs
