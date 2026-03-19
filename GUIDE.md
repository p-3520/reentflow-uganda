# RentFlow Uganda — Complete Setup & Business Guide

## Quick Start

### Files in this package:
- `index.html` — The complete PWA application
- `sw.js` — Service Worker (offline support)
- `manifest.json` — PWA manifest (makes it installable)
- `GUIDE.md` — This file

---

## 🚀 Deploy in 5 Minutes (Free)

### Option A: Vercel (Recommended)
1. Create account at **vercel.com**
2. Click "Add New Project"
3. Drag your entire project folder onto the dashboard
4. Click **Deploy**
5. You get: `https://rentflow-yourname.vercel.app`

**Add custom domain (optional):**
- Buy `rentflowug.com` at Namecheap (~$10/year)
- In Vercel → Settings → Domains → Add domain
- Set Namecheap DNS: CNAME → cname.vercel-dns.com

### Option B: Netlify (Also free)
1. Go to **app.netlify.com**
2. Click "Deploy manually"
3. Drag your project folder
4. Done — live in 60 seconds

### Option C: GitHub Pages
```bash
# Create a GitHub repo named: rentflow-uganda
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOURUSERNAME/rentflow-uganda.git
git push -u origin main

# In GitHub: Settings → Pages → Source: main branch
# URL: https://YOURUSERNAME.github.io/rentflow-uganda
```

---

## 🔐 Add Real Authentication (Supabase — Free)

### Step 1: Create Supabase Project
1. Go to **supabase.com** → Sign up
2. New Project → Name: `rentflow-uganda`
3. Region: `eu-west-1` (closest to Uganda)
4. Save your database password

### Step 2: Database Schema
Run this in Supabase → SQL Editor:

```sql
create table profiles (
  id uuid references auth.users primary key,
  name text,
  phone text,
  plan text default 'Pro',
  created_at timestamptz default now()
);

create table properties (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users on delete cascade,
  name text not null,
  address text,
  type text default 'hostel',
  created_at timestamptz default now()
);

create table rooms (
  id uuid primary key default gen_random_uuid(),
  property_id uuid references properties(id) on delete cascade,
  number text not null,
  type text default 'Single',
  rent integer not null,
  status text default 'vacant'
);

create table tenants (
  id uuid primary key default gen_random_uuid(),
  room_id uuid references rooms(id),
  property_id uuid references properties(id),
  user_id uuid references auth.users on delete cascade,
  name text not null,
  phone text,
  email text,
  id_number text,
  move_in date,
  created_at timestamptz default now()
);

create table payments (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid references tenants(id) on delete cascade,
  month text not null,
  amount integer not null,
  paid boolean default false,
  paid_on date,
  method text,
  created_at timestamptz default now()
);

-- Enable Row Level Security
alter table properties enable row level security;
alter table rooms enable row level security;
alter table tenants enable row level security;
alter table payments enable row level security;

-- Policies
create policy "Users manage own properties" on properties
  for all using (auth.uid() = user_id);

create policy "Users manage own tenants" on tenants
  for all using (auth.uid() = user_id);
```

### Step 3: Connect to App
Add to `index.html` before your script tag:

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const supabase = supabase.createClient(
  'https://YOUR_PROJECT_ID.supabase.co',
  'YOUR_ANON_KEY'
);

// Replace doLogin() with:
async function doLogin() {
  const { data, error } = await supabase.auth.signInWithPassword({
    email: document.getElementById('loginEmail').value,
    password: document.getElementById('loginPass').value,
  });
  if (error) { showAuthError(...); return; }
  state.user = data.user;
  nav('dashboard');
}

// Replace DB.props() calls with:
async function getProperties() {
  const { data } = await supabase
    .from('properties')
    .select('*')
    .eq('user_id', supabase.auth.getUser().id);
  return data;
}
</script>
```

---

## 💳 Add Subscription Billing (Flutterwave)

### Why Flutterwave vs Stripe?
- Flutterwave supports **MTN Mobile Money** and **Airtel Money** directly
- No need for a credit card
- Much easier for Uganda-based businesses

### Setup:
1. Register at **flutterwave.com** → Get API keys
2. Add to your pricing page:

```html
<script src="https://checkout.flutterwave.com/v3.js"></script>
<script>
function subscribe(plan, amount) {
  FlutterwaveCheckout({
    public_key: "FLWPUBK_TEST-XXXX",
    tx_ref: "rf-" + Date.now(),
    amount: amount,  // 20000, 50000, or 120000
    currency: "UGX",
    payment_options: "mobilemoney,ussd,card",
    customer: {
      email: state.user.email,
      name: state.user.name,
      phone_number: state.user.phone,
    },
    callback: function(data) {
      if (data.status === "successful") {
        activateSubscription(plan, data.transaction_id);
      }
    },
    customizations: {
      title: "RentFlow Uganda",
      description: `${plan} Plan — Monthly Subscription`,
      logo: "https://yoursite.com/logo.png",
    },
  });
}
</script>
```

---

## 📱 SMS Integration (Africa's Talking)

### Setup:
1. Register at **africastalking.com** → Create app → Get API key
2. Fund your account (start with UGX 50,000 for ~2,000 SMS)

### Backend Node.js code:
```javascript
const AfricasTalking = require('africastalking');
const at = AfricasTalking({
  apiKey: 'YOUR_API_KEY',
  username: 'YOUR_USERNAME'
});
const sms = at.SMS;

async function sendRentReminder(phone, name, amount, dueDate) {
  const message = `Dear ${name}, your rent of UGX ${amount.toLocaleString()} is due on ${dueDate}. Pay via MTN MoMo: *165*3*0772XXXXXX*AMOUNT# Thank you.`;
  
  const result = await sms.send({
    to: [phone.replace(/^0/, '+256')],
    message,
    from: 'RentFlow'  // Requires sender ID registration
  });
  return result;
}
```

**Cost:** ~UGX 20–30 per SMS. With 100 tenants × 2 reminders = UGX 4,000–6,000/month.

---

## 💼 How to Get Your First Client (30-Day Plan)

### Week 1–2: Build Your List
1. Open Google Maps → search "hostels near Makerere University"
2. Write down 20 names, phone numbers, locations
3. Deploy your app to a live URL first

### Week 3: Warm Outreach
Send this WhatsApp message to each prospect:

> "Hello [Name], I'm [Your Name] from Kampala. I built a simple system for hostel owners to track rent payments and send automatic WhatsApp reminders to tenants. Many landlords here use WhatsApp groups and notebooks — this is much easier. Can I show you in 5 minutes? I'll come to you."

### Week 4: Demo & Close
**Demo script (in order):**
1. Dashboard → "See all your tenants and payments here"
2. Unpaid list → "Know who hasn't paid instantly — no guessing"
3. Mark paid in one tap → show how fast it is
4. WhatsApp receipt → "Tenant gets this automatically"
5. Reminder templates → "System messages them — you don't chase"

**Close:** "Let me set this up for you free for 30 days. No credit card, no contract. If it helps, then UGX 50,000/month — less than one room's rent."

### Objection Handling:
| Objection | Response |
|-----------|----------|
| "I use Excel" | "Excel can't send WhatsApp reminders. This runs automatically." |
| "Too expensive" | "One recovered late payment covers 3 months of subscription." |
| "Not tech-savvy" | "Works on any Android. I'll set it up for you in 10 minutes." |
| "Need to think" | "Let me install it free today — think after you've used it." |

---

## 📣 Marketing Channels

### Free Channels (Start Here)
1. **Facebook Groups** — Search "Uganda Real Estate", "Kampala Landlords", "Makerere Housing"
2. **WhatsApp Business** — Set up professional profile with auto-reply
3. **Google Business Profile** — Free listing on Google Maps
4. **LinkedIn** — Post about property management challenges in Uganda

### Paid Channels (After 10 Clients)
- **Facebook Ads**: UGX 20,000/day, target Uganda ages 30–60, interest: real estate
- **Google Ads**: Target searches for "rental management software Uganda"

### Partnership Channels
- Uganda Real Estate Association (AREA Uganda) — speak at their events
- MTN/Airtel business teams — they want MoMo integration partners
- Local SACCOs with landlord members

---

## 📊 Revenue Model

| Clients | Plan | Monthly Revenue |
|---------|------|----------------|
| 50 × Pro | UGX 50,000 | UGX 2,500,000 |
| 100 × Pro | UGX 50,000 | UGX 5,000,000 |
| 200 × Pro | UGX 50,000 | UGX 10,000,000 |
| 10 Agency | UGX 120,000 | UGX 1,200,000 |

**Year 1 realistic target: 50 Pro clients = UGX 2.5M/month**

---

## 🛠 Tech Stack (When You're Ready to Scale)

| Layer | Technology | Cost |
|-------|-----------|------|
| Frontend | This PWA (Vanilla JS) | Free |
| Hosting | Vercel | Free |
| Database | Supabase (PostgreSQL) | Free up to 500MB |
| Auth | Supabase Auth | Free up to 50,000 users |
| SMS | Africa's Talking | UGX 20–30/SMS |
| Payments | Flutterwave | 1.4% per transaction |
| Email | SendGrid | Free up to 100/day |
| Monitoring | Sentry | Free tier |

**Total monthly infrastructure cost at 200 clients: ~UGX 150,000**
**Revenue at 200 Pro clients: UGX 10,000,000**
**Margin: ~98%** 🔥

---

Built in Kampala. For Kampala. Scale across East Africa.
