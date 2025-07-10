# 📚 theOCEAN Internal SOP Wiki

## 🎉 Overview  
This internal documentation is designed for the engineering team working on theOCEAN WordPress site. It centralizes all SOPs (Standard Operating Procedures) to ensure consistency, streamline development, simplify onboarding, and reduce operational risk.

---

## ✅ Documentation Platform  
**Chosen Platform:** GitHub Wiki  
**Why:**  
- Integrated with the codebase  
- Easy to version control  
- Markdown support  
- Can be cloned locally  

---

## 📁 Folder Structure & Categories
```
/SOP Wiki
│
├── Local Development
│   └── Local Development Environment Setup.md
│
├── Deployment
│   └── Deployment Checklist.md
│
├── Plugin Management
│   └── Plugin and Theme Update Procedures.md
│
├── MemberPress
│   └── MemberPress Configuration.md
│
├── Directorist
│   └── Directory Setup and Customization.md
│
├── SEO
│   └── SEO and Schema Implementation.md
│
├── Backup and Recovery
│   └── Backup and Restore SOP.md
│
├── Security
│   └── Security Protocol Checklist.md
│
├── Code Standards
│   └── Coding Guidelines.md
│
└── Owners & Review Cadence.md
```

---

## 📄 Populated SOPs (Status)

### ✅ Plugin and Theme Update Procedures (Owner: Cara Dong)
1. Backup site via UpdraftPlus
2. Check for plugin license activation (Astra, Elementor, Schema Pro, etc.)
3. Manually update licensed plugins; auto-update safe plugins
4. Post-update testing (layout, SEO, payments, etc.)
5. Use WP Rollback or UpdraftPlus restore if needed

---

### 🖥 Local Development Environment Setup (Owner: Mostafa Elmallah)
1. Install LocalWP (or MAMP/XAMPP alternative)
2. Create site with PHP 8.x and MySQL 5.7+
3. Clone custom theme/plugin repo into `wp-content`
4. Import staging database or use clean WordPress install
5. Configure `wp-config.php` for local dev (`WP_DEBUG`, etc.)
6. Test local build and sync assets

---

### 🚀 Deployment Checklist (Owner: Baser Abrahim)
1. Backup production using UpdraftPlus
2. Deploy code to staging first (via FTP or Git if configured)
3. Verify key user flows (login, payment, listing submission)
4. Push to production when confirmed stable
5. Monitor for errors or plugin conflicts post-deployment

---

### 💳 MemberPress Configuration (Owner: Diego Santiago)
1. Set up Membership Levels (Free, Premium, Corporate)
2. Configure Payment Gateways (Stripe, PayPal)
3. Enable integrations: Downloads, Gifting, BuddyPress
4. Test user registration and restricted content
5. Review renewal and expiration settings

---

### 📇 Directorist Setup & Customization (Owner: Mostafa Elmallah)
1. Install core Directorist plugin and all extensions (Maps, Coupons, Ads, etc.)
2. Configure default directory layout and page shortcodes
3. Enable payment plans (Stripe/PayPal)
4. Customize fields for business listing types
5. Test: Add, edit, search, and view listings

---

### 🔍 SEO and Schema Implementation (Owner: Cara Dong)
1. Configure Yoast or Schema Pro plugin (or both)
2. Link site to Google Search Console via Site Kit
3. Add schema types (e.g., Organization, Article)
4. Test with Rich Results Tool
5. Review and optimize meta titles, slugs, descriptions

---

### 💾 Backup and Recovery SOP (Owner: Baser Abrahim)
1. Use UpdraftPlus with cloud storage (Google Drive, Dropbox, etc.)
2. Set daily or weekly backup schedule
3. Include plugins, themes, uploads, and DB
4. Store backups offsite and locally
5. Restore site via UpdraftPlus in case of failure

---

### 🔐 Security Protocol Checklist (Owner: Diego Santiago)
1. Enable Jetpack Protect and secure login
2. Install WP Limit Login plugin or similar brute force protection
3. Keep WordPress core, plugins, and themes updated
4. Remove unused plugins/themes
5. Restrict admin access by IP or role
6. Review activity logs regularly (e.g., via Jetpack or WP Security plugins)

---

### 📜 Code Standards (Owner: Mostafa + Diego)
1. Use PSR-12 coding standards for PHP
2. Use .editorconfig to enforce consistency across environments
3. Include comments and inline documentation
4. Avoid inline styles in themes/plugins
5. Lint PHP, CSS, JS using respective tools (PHP_CodeSniffer, Stylelint, ESLint)

---

## 👥 SOP Ownership (Balanced)

| SOP Section                          | Owner               |
|--------------------------------------|----------------------|
| Local Development Setup              | Mostafa Elmallah     |
| Deployment Checklist                 | Baser Abrahim        |
| Plugin & Theme Update Procedures     | Cara Dong            |
| MemberPress Configuration            | Diego Santiago       |
| Directorist Setup & Customization    | Mostafa Elmallah     |
| SEO and Schema Implementation        | Cara Dong            |
| Backup and Recovery                  | Baser Abrahim        |
| Security Protocol Checklist          | Diego Santiago       |
| Code Standards                       | Shared: Mostafa + Diego |
| Review Schedule Ownership            | Shared: All          |

---

## 🔐 Access & Permissions
- GitHub Wiki access granted to all internal engineers with `Write` access to the repo  
- Review permissions quarterly to ensure only current team members have editing access

---

## 📆 Quarterly Review Schedule
**Next Review:** October 1, 2025  
**Cadence:** Every 3 months  
**Tasks:**
- Ensure SOPs are still valid  
- Update screenshots, plugin versions, or deprecated tools  
- Reassign owners if needed  

---

## 🔗 Dependencies
- ✅ Coordination with product/dev leads for:
  - Deployment steps  
  - Plugin workflows  
  - Theme changes

- ✅ Input from marketing for:
  - Schema markup  
  - Yoast + Site Kit configuration

- ✅ Access to tools like:
  - Bluehost  
  - WordPress admin  
  - Plugin license keys  
  - UpdraftPlus cloud credentials
