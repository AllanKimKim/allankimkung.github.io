# Allan Kimkung - Portfolio Website Deployment Guide

## 🎯 Your Repository
**GitHub Repo:** https://github.com/AllanKimKim/allankimkung.github.io  
**Live Website (after deployment):** https://AllanKimKim.github.io

---

## 🚀 QUICK DEPLOYMENT (3 Steps)

Since your repository already exists, here's how to add these files:

### Step 1: Download All Website Files
You already have these 6 files:
- `index.html`
- `about.html`
- `portfolio.html`
- `skills.html`
- `contact.html`
- `styles.css`

### Step 2: Upload to Your Repository

**Option A: GitHub Web Interface (Easiest)**
1. Go to: https://github.com/AllanKimKim/allankimkung.github.io
2. Click "Add file" → "Upload files"
3. Drag all 6 files (index.html, about.html, etc.)
4. Scroll down and click "Commit changes"
5. Wait 2-3 minutes

**Option B: GitHub Desktop**
1. Open GitHub Desktop
2. Clone your repository: https://github.com/AllanKimKim/allankimkung.github.io
3. Copy all 6 website files into the repository folder
4. Commit the changes
5. Push to GitHub

**Option C: Command Line**
```bash
git clone https://github.com/AllanKimKim/allankimkung.github.io.git
cd allankimkung.github.io
# Copy all 6 website files here
git add .
git commit -m "Deploy enhanced portfolio website"
git push origin main
```

### Step 3: Visit Your Live Website
After 2-3 minutes, go to: **https://AllanKimKim.github.io**

Your website will be live! 🎉

---

## ✏️ IMPORTANT: Before Uploading

Update these in ALL HTML files:

1. **Email Address**
   - Find: `allan.kimkung@email.com`
   - Replace with: YOUR REAL EMAIL

2. **LinkedIn URL**
   - Find: `https://www.linkedin.com/in/allankimkung`
   - Replace with: YOUR ACTUAL LINKEDIN URL

3. **GitHub Username** (Already updated!)
   - Already changed to: `https://github.com/AllanKimKim` ✅

---

## 📋 Optional Additions

### Add Your Resume PDF
1. Save your CV as `resume.pdf`
2. Upload it to your GitHub repository
3. The "Download Resume" buttons will work automatically

### Add Professional Photo
1. Take/find a professional headshot
2. Save as `profile-photo.jpg`
3. Upload to your repository
4. In `index.html` and `about.html`, find this section:
```html
<div class="profile-photo-large">AK</div>
```
5. Replace with:
```html
<img src="profile-photo.jpg" alt="Allan Kimkung" class="profile-photo-large" style="border-radius: 50%; object-fit: cover;">
```

### Add Elevator Pitch Video
1. Record your pitch
2. Upload to YouTube (Unlisted or Public)
3. Get the YouTube embed code
4. Add to your About page wherever you want

---

## 🔍 Verify Deployment

Once uploaded, check these pages work:
- ✅ https://AllanKimKim.github.io/ (Homepage)
- ✅ https://AllanKimKim.github.io/about.html
- ✅ https://AllanKimKim.github.io/portfolio.html
- ✅ https://AllanKimKim.github.io/skills.html
- ✅ https://AllanKimKim.github.io/contact.html

---

## 📝 For Week 12 Milestone

Add these URLs to your document:

**Section B, Part 2b:** `https://AllanKimKim.github.io`  
**Section C, Part 1:** `https://AllanKimKim.github.io` (after adding video)

---

## ✅ What's Already Included

Your website has ALL Week 12 requirements:
- ✅ Multi-page structure with navigation
- ✅ Enhanced bio with mission/passion/unique value
- ✅ Two complete portfolio projects
- ✅ Testimonials section
- ✅ Download Resume button
- ✅ Consistent branding (teal/seafoam colors)
- ✅ Contact information on every page
- ✅ Responsive design (mobile-friendly)
- ✅ Professional appearance

---

## 🎨 Color Scheme

Your brand colors (already applied):
- Primary: #028090 (Teal)
- Secondary: #00A896 (Seafoam)
- Accent: #02C39A (Mint)

---

## 🆘 Troubleshooting

**Q: Website not showing up?**
- Wait 5 minutes, GitHub Pages can take time
- Check repository settings → Pages → Make sure it's enabled

**Q: Files uploaded but site shows old version?**
- Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)
- Try in incognito/private window

**Q: Getting 404 errors?**
- Make sure `index.html` is in the root folder, not in a subfolder
- Repository name must be exactly: `allankimkung.github.io`

---

**Ready to deploy? Just upload the 6 files to your repository and you're done!** 🚀
