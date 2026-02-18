# TRIO Financial Services Website

A sleek, minimal portfolio website for TRIO Financial Services — licensed financial services provider in Kuwait City.

## 🚀 Deploy to GitHub Pages

Follow these steps to get your website live:

### 1. Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in (or create an account)
2. Click the **+** icon (top right) → **New repository**
3. Repository settings:
   - **Name**: `trio-website` (or any name you prefer)
   - **Visibility**: Public (required for free GitHub Pages)
   - **Initialize**: Leave unchecked (we have files already)
4. Click **Create repository**

### 2. Upload Your Files

**Option A: Using GitHub Web Interface (Easiest)**

1. On your new repo page, click **uploading an existing file**
2. Drag and drop these files:
   - `index.html`
   - `README.md`
3. Scroll down and click **Commit changes**

**Option B: Using Git Command Line**

```bash
# In the folder containing index.html and README.md:
git init
git add .
git commit -m "Initial commit: TRIO website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/trio-website.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. In your repository, click **Settings** (top menu)
2. Scroll down to **Pages** (left sidebar under "Code and automation")
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes

### 4. View Your Live Website

Your site will be live at:
```
https://YOUR-USERNAME.github.io/trio-website/
```

GitHub will show the URL once it's deployed (green box at top of Pages settings).

---

## 🎨 Features

- **Brand Identity**: Pantone 7477C color palette, Futura Medium typography
- **Responsive Design**: Mobile-optimized, works on all devices
- **Contact Form**: Functional form with validation
- **Floating CTA**: Sticky "Get Started" button appears on scroll
- **Animations**: Smooth scroll reveals, hover effects, micro-interactions

## 📝 Customization

To update content:
1. Edit `index.html`
2. Commit and push changes (or re-upload via GitHub web interface)
3. GitHub Pages auto-deploys within 1-2 minutes

## 🌐 Custom Domain (Optional)

To use your own domain (e.g., `www.triokw.com`):

1. In GitHub Pages settings, add your **Custom domain**
2. In your domain registrar (where you bought the domain):
   - Add a CNAME record pointing to `YOUR-USERNAME.github.io`
   - Or add A records pointing to GitHub's IPs:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
3. Wait for DNS propagation (can take up to 24 hours)

[Full custom domain guide →](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

---

## 📧 Contact

- **Email**: info@triokw.com
- **Location**: 6th Floor, Crystal Tower, Ahmed Al Mubarak St., Kuwait City
- **Website**: www.triokw.com

---

Built with HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies.
