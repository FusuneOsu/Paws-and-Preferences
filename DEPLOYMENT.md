# Deployment Guide - Paws & Preferences on Cloudflare Pages

## Prerequisites
- Node.js 16+ installed
- A Cloudflare account (free tier works)
- Git installed

## Setup & Deployment

### 1. Install Dependencies
```bash
npm install
```

### 2. Deploy to Cloudflare Pages

#### Option A: Using Wrangler CLI (Recommended)
```bash
# Login to Cloudflare
npx wrangler login

# Deploy the project
npm run deploy
```

#### Option B: Using Git Integration (Easiest)
1. Push your repository to GitHub/GitLab
2. Go to [Cloudflare Pages Dashboard](https://pages.cloudflare.com)
3. Click "Create a project" → "Connect to Git"
4. Select your repository
5. Set build settings:
   - **Framework preset**: None
   - **Build command**: (leave empty - no build needed)
   - **Build output directory**: . (current directory)
6. Click "Save and Deploy"

#### Option C: Direct Upload
```bash
# Using Wrangler to upload from current directory
npx wrangler pages deploy .
```

## File Structure
```
.
├── index.html          # Main application entry
├── app.html            # Application logic
├── cats.html           # Cat data loading
├── catNames.html       # Cat names fetching
├── catSummary.html     # Summary page
├── swipe.html          # Swipe gesture logic
├── yesNope.html        # Yes/No overlay
├── cardButtons.html    # Card controls
├── images/             # Static images
├── wrangler.toml       # Cloudflare Pages config
├── package.json        # Project dependencies
└── _redirects          # Redirect rules
```

## Features
✅ Static site hosting (no server required)
✅ Global CDN distribution
✅ Free SSL/TLS
✅ Automatic deployments from Git
✅ Zero cold start time
✅ Support for SPA (Single Page Application)

## Custom Domain Setup
1. Go to your Cloudflare Pages project settings
2. Navigate to "Custom domains"
3. Add your domain or subdomain
4. Update DNS records if needed

## Environment Variables (if needed in future)
To add environment variables:
1. Go to project settings → "Environment variables"
2. Add variable and value
3. Redeploy

## Troubleshooting

### "Page not found" errors
- Ensure all `.php` files are renamed to `.html`
- Check that `_redirects` file exists in root

### Styles or scripts not loading
- Verify all resource paths are relative (not absolute)
- Check browser console for CORS issues

### API calls failing
- External APIs should work fine (cat API calls are CORS enabled)
- Check network tab in DevTools

## Performance Tips
- Images in `/images` are automatically cached by Cloudflare
- Consider optimizing images for web
- Leverage Cloudflare's caching rules for better performance

## Next Steps
- Configure analytics in Cloudflare dashboard
- Set up a custom domain
- Enable email notifications for deployments
