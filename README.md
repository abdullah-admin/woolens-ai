# WooLens AI

**From image to words — instantly.**

WooLens AI analyzes your WooCommerce product image and automatically writes the title, descriptions, tags, SEO meta, and WhatsApp share message for you.

---

## How it works

1. Connect your WooLens AI account in **WooLens AI → Settings**
2. Enter your free Google AI Studio (Gemini) API key
3. Open any product, set a featured image, and click **Generate with WooLens AI**
4. Choose which fields to generate (Title, Description, Short Description, Tags, SEO Meta, WhatsApp Message)
5. Fields are filled and saved automatically

---

## Supported AI Model

WooLens AI uses Google Gemini (`gemini-3.1-flash-lite`) for fast, vision-based product content generation across all plans.

---

## Free vs Pro

| Feature | Free | Pro |
|---|---|---|
| Product title, description, short description & tags | Yes | Yes |
| Daily limit | 10/day | Unlimited |
| Output language | English only | 11 languages (English, Roman Urdu, Urdu, Arabic, Hindi, French, Spanish, German, Turkish, Bengali, Malay) |
| Structured HTML descriptions with bullets & taglines | No | Yes |
| Bulk Generate (existing products, up to 30/batch) | No | Yes |
| Bulk Products Creator (upload images by category, up to 30/batch) | No | Yes |
| SEO Meta & Focus Keyword (Yoast SEO & RankMath) | No | Yes |
| 1-Click WhatsApp Message Generator | No | Yes |
| Connected Sites | — | 3 to 25 sites (based on plan) |

---

## Installation

1. Upload `woolens-ai.zip` via **Plugins → Add New → Upload Plugin** and activate
2. Go to **WooLens AI** in the WordPress sidebar → connect your `woolensai.site` account
3. Enter your Google AI Studio Gemini API key
4. Open any WooCommerce product, set a featured image, and click **Generate with WooLens AI**

---

## Requirements

- WordPress 6.0+
- WooCommerce 7.0+
- PHP 8.0+
- Google AI Studio API key (free at aistudio.google.com)

---

## Security

- API keys stored server-side in WordPress options (never exposed to browser)
- All AJAX requests protected by WordPress nonces
- Capability check on every request (`edit_products` / `manage_options`)
- Same-site image host validation & decoded binary image verification
- Input sanitization & output escaping throughout

---

## File Structure

```
woolens-ai/
├── woolens-ai.php                  ← Plugin bootstrap
├── includes/
│   ├── class-rate-limiter.php      ← Daily usage tracking
│   ├── class-ai-client.php         ← Gemini API integration
│   └── class-updater.php           ← Plugin update checker
├── admin/
│   ├── class-settings-page.php     ← Account connect & settings
│   ├── class-product-editor.php    ← Single product generator + AJAX
│   ├── class-bulk-generator.php    ← Bulk generate for existing products
│   ├── class-bulk-products.php     ← Bulk create products from images
│   └── class-deactivation.php      ← Deactivation feedback modal
└── assets/
    └── css/admin.css
```

---

## Changelog

### 1.4.2
- Fixed: Popup field checkboxes (Title, Description, Short Description) now respected in single & bulk generators
- Fixed: `resolve_prompt_key()` now generates SEO meta & focus keyword when Tags are unchecked on Pro
- Fixed: Elementor layout data is only cleared when Description is actually replaced
- Fixed: Bulk Products now uses store WooCommerce currency symbol instead of hardcoded `Rs.`
- Fixed: Disconnecting account now unlinks site from server and clears `woolens_pro` user meta
- Security: Added decoded image binary check in Bulk Products and XSS escaping in SEO fallback notice

### 1.4.1
- Updated plugin server URL and URI to `www.woolensai.site`
- Added focus keyword generation for Yoast SEO and RankMath
- Added Bulk Generate, Bulk Products, WhatsApp Message, and Deactivation Feedback
