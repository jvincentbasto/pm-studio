# Influential Platforms

## ERD Type Distinctions

- Industry/Enterprise ERDs
  - What kind of business is this?
- Product/Platform ERDs
  - What kind of software is this?

## Roadmaps

**Progression:**

```sh
Core concepts
  ↓
Simple Applications
  ↓
Business Systems
  ↓
Enterprise Systems
  ↓
Famous Real-World Platforms
  ↓
Highly Complex Systems

```

```sh
ERD Library
│
├── 00. Core Erds
│
├── 01. Content
├── 02. Community
├── 03. Commerce
├── 04. Productivity
├── 05. Business
├── 06. Education
├── 07. Operations
├── 08. Enterprise
├── 09. Financial
│
└── 20. Product / Platform Erds
  │
  ├── Maps & Location
  ├── Cloud & Storage
  ├── Media
  ├── Communication
  ├── Developer Platforms
  ├── Marketplaces
  ├── Financial Platforms
  ├── Productivity
  ├── Search & Information
  ├── Social Platforms
  ├── Internet Infrastructure
  └── Legendary Systems

```

## 🗺️ Maps, Location & Travel

**Lessons / Takeaways:**

- Geolocation
- Maps
- Routes
- Places
- Reviews
- Reservations
- Pricing
- Drivers/Providers
- Real-Time Status
- Location History
- Google Maps in particular would be a fantastic advanced ERD.

```sh
# Samples

├── Google Maps
├── Waze
├── Google Earth
├── OpenStreetMap
├── Airbnb
├── Booking.com
├── Expedia
├── TripAdvisor
└── Uber

```

## ☁️ Cloud Storage & File Platforms

```sh
# Samples

├── Google Drive
├── Dropbox
├── OneDrive
├── Box
├── Google Photos
└── iCloud

```

**Lessons / Takeaways:**

- Files
- Folders
- Hierarchical Structures
- Sharing
- Permissions
- Storage Quotas
- Versions
- Trash/Recovery
- Synchronization
- Collaboration
- Google Drive is especially interesting because it overlaps heavily with your Core ERDs.

## 🎥 Video & Media Platforms

**Lessons / Takeaways:**

```sh
# YouTube alone can become a massive ERD exercise

# Flow
Content
  ↓
Media
  ↓
Metadata
  ↓
Engagement
  ↓
Recommendations
  ↓
Subscriptions
  ↓
Monetization

```

```sh
# Samples

├── YouTube
├── Netflix
├── Spotify
├── Twitch
├── TikTok
├── Instagram
├── Pinterest
└── Flickr

```

## 💬 Communication & Collaboration

**Lessons / Takeaways:**

- Conversations
- Messages
- Channels
- Groups
- Threads
- Participants
- Presence
- Attachments
- Reactions
- Calls
- Notifications
- Permissions

```sh
# Samples


├── Gmail
├── Slack
├── Discord
├── Microsoft Teams
├── WhatsApp
├── Telegram
├── Zoom
├── Google Meet
└── Messenger

```

## 💻 Developer Platforms

**Lessons / Takeaways:**

```sh
# GitHub is an excellent advanced ERD

# Introduces:
User
├─ Organizations
│  ├─ Teams
│  └─ Members
└─ Repositories
  ├─ Branches
  ├─ Commits
  ├─ Pull Requests
  ├─ Issues
  ├─ Labels
  ├─ Releases
  ├─ Actions
  ├─ Packages
  └─ Discussions

```

```sh
# Samples

├── GitHub
├── GitLab
├── Bitbucket
├── Stack Overflow
├── npm
├── Docker Hub
├── Jira
├── Confluence
└── Vercel

```

## 🛒 Marketplaces

**Lessons / Takeaways:**

```sh
# particularly good because they combine multiple domains:

# Introduces (Marketplace):
├── Sellers
├── Buyers
├── Products
├── Catalog
├── Orders
├── Payments
├── Shipping
├── Reviews
├── Promotions
└── Disputes

```

```sh
# Samples

├── Amazon
├── eBay
├── Etsy
├── Alibaba
├── Shopify
├── Mercado Libre
└── Facebook Marketplace

```

## 💳 Financial Platforms

**Lessons / Takeaways:**

```sh
# great for progressing beyond ordinary banking ERDs:

# Flow:
Customer
 ↓
Wallet / Account
 ↓
Transaction
 ↓
Payment
 ↓
Settlement
 ↓
Fees
 ↓
Refund
 ↓
Dispute

```

```sh
# Samples

├── PayPal
├── Stripe
├── Payoneer
├── Wise
├── Revolut
├── Venmo
└── Cash App

```

## 📊 Productivity / Knowledge

**Lessons / Takeaways:**

Notion would be particularly interesting because its data model is much more flexible than a conventional application.

```sh
# Samples

├── Notion
├── Evernote
├── Trello
├── Asana
├── Monday.com
├── Google Docs
├── Google Sheets
├── Google Calendar
└── Microsoft OneNote

```

## 🔎 Search & Information

**Lessons / Takeaways:**

```sh
# Introduces:
Indexing
Ranking
Search Queries
Documents
Categories
Personalization
Recommendations
Moderation
Voting

```

```sh
# Samples

├── Google Search
├── Bing
├── DuckDuckGo
├── Google News
├── Wikipedia
└── Reddit

```

## 🧑‍🤝‍🧑 Social & Community

**Lessons / Takeaways:**

```sh
# Introduces:

Social Media
├── Instagram → media-centric
├── Reddit    → community-centric
├── LinkedIn  → professional-network-centric
├── TikTok    → short-video-centric
└── X         → conversation-centric

```

```sh
# Samples

├── Facebook
├── Instagram
├── X / Twitter
├── Reddit
├── LinkedIn
├── TikTok
├── Snapchat
├── Pinterest
└── Threads

```

## 🧠 Infrastructure Behind the Internet

**Lessons / Takeaways:**

```sh
# These aren't necessarily applications users think about
# but they're extremely influential systems

# Introduces:
├── DNS
├── CDN
├── Web Hosting
├── Cloud Storage
├── Cloud Computing
├── Container Registry
├── Package Registry
├── Authentication Provider
├── Payment Gateway
├── Email Delivery Platform
├── Search Engine
└── Analytics Platform

```

```sh
# Samples

Cloudflare
AWS
Google Cloud
Azure
Vercel
Netlify
Firebase
Supabase
Auth0
Stripe
SendGrid
Twilio
```

## 🚀 Legendary Systems

**Lessons / Takeaways:**

Creates a special section for systems that have had enormous influence on software.

I would not try to reproduce their actual private database schemas. Your goal would be:

- What would my ERD look like?
  - If I had to design a production-grade system that provides the core functionality of this product

```sh
# Samples

Legendary/Influential Systems
├── Google Search
├── Google Maps
├── Google Drive
├── YouTube
├── Gmail
├── GitHub
├── Wikipedia
├── Amazon
├── Netflix
├── Spotify
├── Uber
├── Airbnb
├── Facebook
├── Instagram
├── Reddit
├── LinkedIn
├── WhatsApp
├── Slack
├── Discord
├── Stripe
├── PayPal
├── Shopify
├── Dropbox
├── Notion
└── ChatGPT / AI Platforms

```
