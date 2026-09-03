Welcome to the Nisar-social-website wiki!
Nisar Social

Nisar Social is a modern, responsive social media and creator platform that integrates social networking, article publishing, professional profiles, affiliate monetization, content creation, and website building within a unified digital workspace.

🚀 Features

🏠 Home

- Modern, responsive landing page
- Platform overview
- Quick access to creator tools
- Featured platform capabilities

🌐 Vibe

- Social feed interface
- Posts and creator updates
- Like, comment, and share functionality
- Trending topics section

📝 Articles

- Article discovery page
- Long-form content layout
- Author information
- Published article listings

✍️ Publish Article

- Article title field
- Author information
- Content editor
- Local article publishing
- Browser-based storage for prototyping

👤 Professional Profile

- Creator and professional identity
- Biography and skills
- Content statistics
- Professional presentation

💰 Affiliate Hub

- Affiliate link management interface
- Monetization categories
- Affiliate disclosure
- Copy-link functionality

🎨 Create Studio

Create multiple types of content from a single workspace:

- Social posts
- Articles
- Websites
- Creator content

🌍 Website Builder

- Website title editor
- Subtitle editor
- Call-to-action customization
- Live preview
- No-code interface

ℹ️ About Us

- Mission
- Platform principles
- Product vision
- Future technology roadmap

📱 Responsive Design

Nisar Social is designed to support:

- Desktop devices
- Tablets
- Mobile devices
- Touch interfaces

The interface automatically adapts to various screen sizes.

🛠️ Technology Stack

The current prototype uses:

- HTML5
- CSS3
- Vanilla JavaScript
- LocalStorage
- Responsive CSS
- Modern UI components

No framework or build system is required for the current prototype.

📂 Project Structure

nisar-social/
│
├── index.html
├── about.html
├── articles.html
├── publish.html
├── profile.html
├── affiliate.html
├── vibe.html
├── create.html
├── website.html
│
├── assets/
│   ├── style.css
│   └── app.js
│
└── README.md

▶️ Run Locally

Clone or extract the project, then start a local server:

python -m http.server 8080

Open the following URL in your browser:

http://localhost:8080

The static version can also be deployed directly to a compatible hosting platform.

🔐 Current Data Model

The prototype uses browser "localStorage" to store article data.

Example storage key:

ns_articles

This approach is suitable for demonstrations and prototyping only.

For production use, LocalStorage should be replaced with persistent server-side storage.

☁️ Production Architecture

The recommended production architecture is:

Nisar Social
│
├── Next.js / React
│
├── Firebase Authentication
│
├── Firestore
│   ├── users
│   ├── posts
│   ├── comments
│   ├── likes
│   ├── follows
│   ├── articles
│   ├── affiliate_links
│   └── analytics
│
├── Firebase Storage
│   ├── avatars
│   ├── images
│   └── media
│
├── Cloud Functions
│   ├── moderation
│   ├── notifications
│   ├── analytics
│   ├── affiliate tracking
│   └── scheduled jobs
│
└── Admin Dashboard

🔒 Security Requirements

Before deploying to production, implement:

- Firebase Security Rules
- Authentication-based authorization
- Role-based access control
- Server-side validation
- Rate limiting
- Content moderation
- Affiliate-link validation
- Abuse prevention
- Secure analytics events
- Audit logging
- Backup and recovery procedures

Client-side validation must never be treated as sufficient for security.

📊 Planned Features

Future versions may include:

- User registration and login
- Follow system
- Real-time notifications
- Direct messaging
- Image and video uploads
- Comments and reactions
- Creator verification
- Professional badges
- Advanced article editor
- Search engine optimization
- Search functionality
- Hashtags
- Explore page
- Creator analytics
- Affiliate click tracking
- Revenue dashboard
- Administrative moderation
- AI content assistant
- AI article generation
- AI social post generation
- Firebase Cloud Functions
- Multi-user website builder
- Custom domains
- Subscription plans

💡 Product Vision

Nisar Social aims to become a unified platform where creators and professionals can:

Connect → Create → Publish → Grow → Monetize

Rather than relying on multiple disconnected tools, users can manage their digital presence through a single, centralized workspace.

📄 License

This project is intended as an original project starter for the Nisar Social platform and may be customized as needed.

👨‍💻 Project

Nisar Social

A creator-first social platform concept focused on:

«Connect. Create. Publish. Grow.»