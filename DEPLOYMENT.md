# GitHub Deployment Guide

## Step 1: Initialize Git Repository

```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio commit - Added projects, carousel, and real content"
```

## Step 2: Create GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. **Repository name**: `portfolio` (or any name you prefer)
3. **Visibility**: **Public** (recommended for free GitHub Pages)
4. **DO NOT** check "Initialize with README" (you already have files)
5. Click **"Create repository"**

## Step 3: Push to GitHub

After creating the repo, GitHub will show you commands. Use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

**Replace `YOUR_USERNAME` with your actual GitHub username!**

## Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**, select:
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes for deployment

## Step 5: Access Your Live Site

Your portfolio will be live at:

```
https://YOUR_USERNAME.github.io/portfolio
```

## What People Can See

### Live Website (Public to Everyone)

- ✅ Your rendered portfolio
- ✅ All projects, images, videos
- ✅ Interactive features (carousel, animations)

### Source Code (Public if repo is public)

- ✅ HTML, CSS, JavaScript files
- ✅ Project images and videos
- ✅ Folder structure
- ✅ **This is GOOD** - shows your coding skills to recruiters!

## Privacy Notes

**Your code will be visible if the repo is public, but:**

- ✅ This is **normal** for portfolio websites
- ✅ Shows **transparency** and coding skills
- ✅ Recruiters **appreciate** seeing clean code
- ✅ No sensitive data (just HTML/CSS/JS)

**If you want to keep code private:**

- You need **GitHub Pro** ($4/month)
- Or use a different hosting service (Netlify, Vercel)

## Updating Your Portfolio

After making changes:

```bash
git add .
git commit -m "Updated project images"
git push
```

GitHub Pages will automatically redeploy in 1-2 minutes.

## Troubleshooting

**Site not loading?**

- Wait 2-3 minutes after enabling Pages
- Check Settings → Pages for deployment status
- Ensure branch is set to `main` and folder is `/`

**Images not showing?**

- All image paths should be relative (e.g., `assets/images/...`)
- Check that files are committed to git

**Video not playing?**

- GitHub Pages supports `.m4v` and `.mp4` files
- Large files (>100MB) won't work - yours is 19MB ✅

## Custom Domain (Optional)

To use your own domain (e.g., `omobolajiadams.com`):

1. Buy domain from Namecheap, Google Domains, etc.
2. Add `CNAME` file to repository with your domain
3. Configure DNS records
4. Update GitHub Pages settings

See: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
