# WooLens AI — WordPress / WooCommerce Plugin (`woolens-ai`)

> **AI Maintenance Rule:** Whenever you make a major update (new classes, AJAX actions, options/meta keys, prompts, version bumps, or server API contract changes), update this `AGENTS.md` (and `../woolens-admin/AGENTS.md` if server-facing) in the same task so agents can onboard in one read.

## 1. Overview & Stack
- **Role:** WordPress/WooCommerce plugin (current version `1.4.2`) that analyzes product images with Google Gemini (`gemini-3.1-flash-lite`) to generate titles, descriptions, short descriptions, tags, Yoast/RankMath SEO meta, and WhatsApp share templates.
- **Requires:** WordPress `6.0+`, WooCommerce `7.0+`, PHP `8.0+`, user's Google AI Studio API key.
- **SaaS Server:** `WOOLENS_SERVER_URL` = `https://www.woolensai.site` (implemented in `../woolens-admin`).
- **Bootstrap (`woolens-ai.php`):** Defines `WOOLENS_VERSION` (`1.4.2`), `WOOLENS_FREE_MODEL` (`gemini-3.1-flash-lite`), `WOOLENS_SERVER_URL`; boots all classes on `plugins_loaded` only when `WooCommerce` is active; activation hook creates table `{$wpdb->prefix}woolens_usage (id, user_id, used_date, count)`.

## 2. File Map (Read Only What You Need)

### `includes/`
- `includes/class-ai-client.php` (`WOOLENS_AI_Client`):
  - `generate($api_key, $model, $image_url, $mode, $opts)` — fetches same-site image (`fetch_image`: `wp_http_validate_url` + case-insensitive host match, allowed JPEG/PNG/GIF/WebP, `<=4MB`).
  - `generate_from_base64($api_key, $model, $b64, $mime, $mode, $opts)` — used by Bulk Products.
  - `resolve_prompt_key($mode, $is_pro, $want_tags, $want_seo)` — selects prompt/token config: `title`, `description`, `both`, `both_tags`, `both_pro`, `both_pro_tags`, `both_pro_seo_only` (Pro+SEO without Tags), `both_pro_seo`, `both_seo`.
  - Calls Gemini `v1beta` (`temperature: 0.1`), parses JSON with fallbacks (`parse_json`, `format_result` prepends `<p><strong>tagline</strong></p>`), sanitizes fields via `sanitize_text_field` / `wp_kses_post`.
- `includes/class-rate-limiter.php` (`WOOLENS_Rate_Limiter`):
  - `FREE_DAILY_LIMIT = 10`. Queries/increments `{$wpdb->prefix}woolens_usage`.
  - `can_generate($user_id)` and `status($user_id)` call `WOOLENS_Settings_Page::is_pro()` (never trust stale user meta).
- `includes/class-updater.php` (`WOOLENS_Updater`):
  - Fetches `WOOLENS_SERVER_URL/api/plugin/version` (12h transient `woolens_remote_version`); hooks `admin_notices`, `pre_set_site_transient_update_plugins`, `plugins_api`.

### `admin/`
- `admin/class-settings-page.php` (`WOOLENS_Settings_Page`):
  - Admin menu `woolens-ai`; settings group `woolens_options` (`woolens_gemini_key`, `woolens_language`, `woolens_tone`).
  - `is_pro($force_fresh = false)` calls `POST /api/license/check` with `{ token, site: home_url() }` (10m transient `woolens_pro_<md5>`). Captures 401/403 errors into `woolens_auth_error` transient and displays them in Account card.
  - Account actions (`woolens_account_nonce`): Connect (`POST /api/auth/token`), Refresh (`is_pro(true)`), Check Updates, Disconnect (`POST /api/license/disconnect` + clears all `woolens_auth_*` options, transients, and `woolens_pro` user meta).
- `admin/class-product-editor.php` (`WOOLENS_Product_Editor`):
  - Enqueues `WOOLENS` localized object & renders popup/status bar + Pro WhatsApp copy UI on `post.php` / `post-new.php` for `product`.
  - `wp_ajax_woolens_generate` (`woolens_nonce`, `edit_products`): forces `is_pro(true)`, checks rate limit, generates, updates ONLY checked fields (`want_title`, `want_desc`, `want_short`, `want_tags`, `want_seo`), writes Yoast/RankMath + `_woolens_seo_*` meta, clears `_elementor_data` ONLY if `want_desc` replaced description, purges caches, increments usage.
- `admin/class-bulk-generator.php` (`WOOLENS_Bulk_Generator`):
  - Bulk action `woolens_bulk_generate` on `edit-product` (max 30 IDs stored in 30m transient `woolens_bulk_<key>`), hidden page `woolens-bulk` (Pro-only).
  - `wp_ajax_woolens_bulk_generate` (`woolens_bulk_nonce`, `edit_products`): processes sequentially (1500ms delay), respects `want_title/desc/short/tags/seo`, clears Elementor only on description update, increments usage.
- `admin/class-bulk-products.php` (`WOOLENS_Bulk_Products`):
  - Submenu `woolens-bulk-products`: category grid -> upload builder (max 30 images, dynamic store currency symbol).
  - `wp_ajax_woolens_bp_process` (`woolens_bp_nonce`, `edit_products`, Pro-only): validates `product_cat`, strict `base64_decode` + `getimagesizefromstring()` MIME check, sideloads image, creates `WC_Product_Simple`, respects `want_title/desc/short/tags/seo/wa`, saves `_woolens_wa_message`, increments usage.
- `admin/class-deactivation.php` (`WOOLENS_Deactivation`):
  - Renders feedback modal on `plugins.php`; `wp_ajax_woolens_deactivation_feedback` (`woolens_deact_nonce`) sends non-blocking POST to `/api/plugin/feedback`.
- `assets/css/admin.css`: Minimal disabled button pulse animation.

## 3. Stored Keys Reference
- **WP Options:** `woolens_version`, `woolens_gemini_key`, `woolens_language`, `woolens_tone`, `woolens_auth_token`, `woolens_auth_name`, `woolens_auth_email`, `woolens_auth_plan`, `woolens_auth_plan_expires`, `woolens_auth_plan_label`, `woolens_auth_sites_limit`, `woolens_auth_sites_used`.
- **Transients:** `woolens_pro_<md5(token)>`, `woolens_auth_error`, `woolens_remote_version`, `woolens_bulk_<key>`.
- **Post Meta:** `_yoast_wpseo_*` / `rank_math_*`, `_woolens_seo_title`, `_woolens_seo_desc`, `_woolens_wa_message`.
- **User Meta:** `woolens_pro` (compatibility mirror only, cleared on disconnect).
- **Custom Table:** `{$wpdb->prefix}woolens_usage`.

## 4. Packaging & Release Rules
- Distribution zip (`../woolens-ai.zip`) must contain a single root `woolens-ai/` folder with ONLY: `woolens-ai.php`, `README.md`, `admin/`, `includes/`, `assets/`.
- Exclude `.git/`, `.claude/`, `AGENTS.md`, `CLAUDE.md` (and never ship stray dirs).
- Keep `woolens-ai.php` (`Version:` & `WOOLENS_VERSION`), `README.md`, and `../woolens-admin/app/api/plugin/version/route.js` (`FALLBACK_VERSION`) in sync on every release.
- GitHub Release asset **must** be uploaded as exact filename `woolens-ai.zip` (not GitHub's auto-generated `Source code (zip)`), because `/dashboard` and `/api/plugin/version` (`assets[0].browser_download_url`) depend on it.
- For local WordPress testing against `http://localhost:3000`, temporarily switch `WOOLENS_SERVER_URL` in `woolens-ai.php` and revert to `https://www.woolensai.site` before building the release zip.
