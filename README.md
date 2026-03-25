# Modern Business Website Template

A clean, professional single-page business website template built with HTML5, CSS3, and Bootstrap 5. Features a modern design with a blue, gray, black, and white color palette, premium fonts, and fully responsive layout.

## 🎨 Features

- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Premium Typography**: Uses Playfair Display and DM Sans from Google Fonts
- **Premium Icons**: Bootstrap Icons library included
- **Modern Design**: Clean, professional aesthetic with smooth animations
- **Easy Customization**: Well-commented code and CSS variables for quick theme changes
- **Performance Optimized**: Lightweight and fast-loading
- **Browser Compatible**: Works on all modern browsers

## 📁 File Structure

```
your-website/
│
└── index.html          # Main HTML file (everything is in this single file)
```

This is a **single-file template** - all HTML, CSS, and JavaScript is contained in `index.html` for maximum simplicity.

## 🚀 Quick Start

1. **Download/Unzip** the template
2. **Open** `index.html` in any modern web browser
3. **That's it!** The website is ready to view

To edit:
- Open `index.html` in any text editor (VS Code, Sublime Text, Notepad++, etc.)
- Make your changes
- Save and refresh your browser to see updates

## 🎨 Customization Guide

### 1. Changing Colors

All colors are defined as CSS variables at the top of the `<style>` section. Find this section in the code:

```css
:root {
    /* Primary Color Palette */
    --primary-blue: #2563eb;
    --primary-blue-dark: #1e40af;
    --primary-blue-light: #60a5fa;
    
    /* Neutral Palette */
    --gray-50: #f8fafc;
    /* ... more colors ... */
}
```

**To change the primary color:**
- Replace the `--primary-blue` values with your brand color
- The entire site will update automatically

### 2. Updating Company Information

#### Brand Name
Find this line (appears in navbar and footer):
```html
<a class="navbar-brand" href="#home">
    Modern<span>Biz</span>
</a>
```
Replace `Modern` and `Biz` with your company name.

#### Contact Information
Find the contact section and update:
```html
<div class="contact-item">
    <i class="bi bi-geo-alt-fill"></i>
    <h4>Our Office</h4>
    <p>
        123 Business Avenue, Suite 500<br>  <!-- UPDATE THIS -->
        New York, NY 10001<br>               <!-- UPDATE THIS -->
        United States                         <!-- UPDATE THIS -->
    </p>
</div>
```

Update phone numbers, email addresses, and business hours in the same way.

### 3. Replacing Images

The template uses Unsplash images. Find image tags like:

```html
<img src="https://images.unsplash.com/photo-XXXXXX?w=800&q=80" 
     alt="Team collaboration in modern office">
```

**To use your own images:**

**Option A: Use online images**
```html
<img src="https://yourwebsite.com/images/your-photo.jpg" 
     alt="Your description">
```

**Option B: Use local images**
1. Create an `images` folder next to `index.html`
2. Add your images to this folder
3. Update the src:
```html
<img src="images/your-photo.jpg" alt="Your description">
```

**Key images to replace:**
- Hero background: Line ~229 in CSS (background-image URL)
- Contact section background: Line ~661 in CSS
- About Us image: Line ~1081 in HTML

### 4. Updating Text Content

#### Hero Section
Find and update:
```html
<h1>Transform Your Business with Professional Solutions</h1>
<p class="lead">
    We deliver innovative strategies...  <!-- UPDATE THIS -->
</p>
```

#### Services
Each service card has this structure:
```html
<div class="service-card">
    <div class="service-icon">
        <i class="bi bi-lightbulb-fill"></i>  <!-- Change icon -->
    </div>
    <h3>Strategic Consulting</h3>           <!-- Update title -->
    <p>
        Navigate complex business...         <!-- Update description -->
    </p>
</div>
```

**Available Bootstrap Icons**: Browse at https://icons.getbootstrap.com/
Just replace `bi-lightbulb-fill` with any icon name like `bi-rocket`, `bi-graph-up`, etc.

#### Statistics
Update the hero statistics:
```html
<div class="hero-stat">
    <span class="hero-stat-number">500+</span>      <!-- Update number -->
    <span class="hero-stat-label">Projects Completed</span>  <!-- Update label -->
</div>
```

### 5. Modifying Sections

#### Add a New Service Card
Copy this entire block and paste it with the other service cards:

```html
<div class="col-lg-4 col-md-6 mb-4">
    <div class="service-card animate-on-scroll">
        <div class="service-icon">
            <i class="bi bi-YOUR-ICON"></i>
        </div>
        <h3>Your Service Name</h3>
        <p>Your service description...</p>
        <a href="#contact" class="service-link">
            Learn More
            <i class="bi bi-arrow-right"></i>
        </a>
    </div>
</div>
```

#### Remove a Section
Simply delete the entire `<section>` tag and everything inside it. Don't forget to also remove the corresponding navigation link.

### 6. Social Media Links

Find the social links in the footer:
```html
<a href="#" class="social-link" aria-label="Facebook">
    <i class="bi bi-facebook"></i>
</a>
```

Replace `#` with your social media URL:
```html
<a href="https://facebook.com/yourpage" class="social-link" aria-label="Facebook">
    <i class="bi bi-facebook"></i>
</a>
```

### 7. Form Functionality

The contact form currently shows an alert when submitted. To connect it to a real backend:

**Option A: Use a form service (easiest)**
- Use services like Formspree, Basin, or Netlify Forms
- Follow their documentation to add the action attribute

**Option B: Build your own backend**
- Create a PHP, Node.js, or Python script
- Update the form handling JavaScript (around line 1477)

### 8. Changing Fonts

Current fonts are loaded from Google Fonts (line 11-13):
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
```

**To use different fonts:**
1. Visit [Google Fonts](https://fonts.google.com/)
2. Select your fonts
3. Copy the new `<link>` code
4. Replace the existing link
5. Update the CSS variables:
```css
--font-display: 'YourDisplayFont', serif;
--font-body: 'YourBodyFont', sans-serif;
```

## 🎯 Common Modifications

### Changing Section Order
Cut and paste entire `<section>` blocks to reorder them. Make sure to keep the IDs for navigation to work.

### Adjusting Spacing
Modify the section padding variable:
```css
--section-padding: 100px;  /* Change to 80px or 120px, etc. */
```

### Changing Button Styles
Find the button classes (`.btn-custom`, `.btn-primary-custom`) around line 279 in the CSS and modify colors, sizes, or borders.

### Making Text Smaller/Larger
Adjust the base font size in the `body` style (line 205):
```css
font-size: 16px;  /* Change to 14px or 18px */
```

## 📱 Responsive Breakpoints

The template uses Bootstrap's responsive breakpoints:
- **Mobile**: < 576px
- **Tablet**: 576px - 991px
- **Desktop**: > 992px

Custom mobile styles start at line 1408. Modify these to adjust mobile behavior.

## 🛠️ Technical Details

### External Resources Used
- **Bootstrap 5.3.2**: Layout and components
- **Bootstrap Icons 1.11.3**: Icon library
- **Google Fonts**: Playfair Display & DM Sans
- **Unsplash**: Demo images (replace with your own)

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 💡 Tips for Customization

1. **Always test responsiveness** - Check on mobile after making changes
2. **Use the browser inspector** - Right-click > Inspect to find elements quickly
3. **Keep backups** - Save a copy before making major changes
4. **One change at a time** - Test after each modification
5. **Use find/replace** - For bulk text updates (e.g., company name throughout)

## 🎨 Color Palette Reference

The template uses this color system:

| Variable | Hex Code | Usage |
|----------|----------|-------|
| `--primary-blue` | #2563eb | Primary brand color |
| `--primary-blue-dark` | #1e40af | Hover states, dark accents |
| `--primary-blue-light` | #60a5fa | Highlights, light accents |
| `--gray-900` | #0f172a | Main text, headings |
| `--gray-700` | #334155 | Body text |
| `--gray-600` | #475569 | Secondary text |
| `--gray-200` | #e2e8f0 | Borders, dividers |
| `--gray-50` | #f8fafc | Light backgrounds |

## 🚀 Deployment

### Option 1: Netlify (Recommended)
1. Create account at netlify.com
2. Drag and drop your folder
3. Your site is live!

### Option 2: GitHub Pages
1. Create a GitHub repository
2. Upload index.html
3. Enable GitHub Pages in settings
4. Access at username.github.io/repository-name

### Option 3: Traditional Hosting
1. Use any web host (Bluehost, SiteGround, etc.)
2. Upload via FTP
3. Access via your domain

## 📞 Support

If you need help:
- Check the comments in the HTML file (there are helpful notes throughout)
- Review this README carefully
- Search for Bootstrap 5 documentation for component questions
- Check Bootstrap Icons documentation for icon options

## 📝 License

This template is provided as-is for commercial and personal use. You're free to modify and distribute it.

---

**Created with ❤️ using Bootstrap 5, Google Fonts, and Bootstrap Icons**
