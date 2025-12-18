# Personal Branding Website

A modern, interactive personal branding website with smooth animations, hover effects, and a long scrolling layout.

## ✨ Features

- **🎨 Beautiful Design**: Modern dark theme with gradient accents
- **✨ Hover Effects**: Interactive elements that respond to user interaction
- **🌊 Floating Animations**: Animated background shapes that float continuously
- **📱 Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **🔗 Social Media Integration**: Links to all your social media profiles
- **📜 Long Scrolling Page**: Multiple sections for a comprehensive portfolio
- **⚡ Smooth Animations**: Scroll-triggered animations and smooth transitions
- **🎯 Scroll to Top**: Button appears when scrolling down
- **💫 Loading Screen**: Elegant loading animation on page load

## 🚀 Quick Start

1. Open `index.html` in your web browser
2. That's it! No build process required - it's pure HTML, CSS, and JavaScript

## 📝 Customization Guide

### Personal Information

1. **Update Your Name**: 
   - Search for "Your Name" and replace with your actual name
   - Update the `<title>` tag in the `<head>` section

2. **Update Contact Information**:
   - Find the contact section and update:
     - Email address
     - Phone number
     - Location

3. **Update Social Media Links**:
   - Find all social media icons (in hero and contact sections)
   - Replace `href="#"` with your actual profile URLs
   - Available platforms: GitHub, LinkedIn, Twitter, Instagram, Dribbble, Behance

### Content Customization

1. **About Section**:
   - Update the description text with your own story
   - Modify the statistics (Projects Completed, Years Experience, Happy Clients)

2. **Skills Section**:
   - Update skill cards with your own skills
   - Adjust skill levels by changing `data-level` values (0-100)
   - Update icons if needed (using Font Awesome classes)

3. **Projects Section**:
   - Update project cards with your actual projects
   - Add project descriptions and technologies used
   - Update project links (both external and GitHub links)

4. **Experience Section**:
   - Update timeline items with your work history
   - Modify dates, company names, and job descriptions

5. **Profile Image**:
   - Add your profile image by replacing the `.profile-image` div
   - Or add a background image to the `.profile-image` class in CSS:
     ```css
     .profile-image {
         background-image: url('your-image.jpg');
         background-size: cover;
         background-position: center;
     }
     ```

### Color Customization

Edit the CSS variables in `styles.css` at the top:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Secondary color */
    --accent-color: #ec4899;       /* Accent color */
    --dark-bg: #0f172a;            /* Background color */
    --dark-secondary: #1e293b;     /* Secondary background */
    --text-primary: #ffffff;       /* Primary text */
    --text-secondary: #cbd5e1;     /* Secondary text */
}
```

### Adding New Sections

To add a new section:

1. Add HTML structure in `index.html`
2. Add navigation link in the navbar
3. Style the section in `styles.css`
4. Add scroll animations in `script.js` if needed

## 📂 File Structure

```
personal/
│
├── index.html      # Main HTML file
├── styles.css      # All styles and animations
├── script.js       # Interactive functionality
└── README.md       # This file
```

## 🎨 Features Breakdown

### Hover Effects
- Navigation links underline on hover
- Buttons lift and glow on hover
- Cards elevate with shadow effects
- Social icons scale and rotate
- Project cards reveal overlay with links
- Skill cards highlight on hover

### Floating Animations
- 6 gradient shapes float in the background
- Continuous smooth animations
- Different speeds and directions
- Mouse parallax interaction

### Clickable Elements
- Navigation menu with smooth scrolling
- Project links (external and GitHub)
- Social media icons
- Contact form submission
- Scroll to top button
- Buttons with ripple effects

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📱 Responsive Breakpoints

- Desktop: 1200px and above
- Tablet: 768px - 1199px
- Mobile: Below 768px

## 💡 Tips

1. **Performance**: The website is optimized for performance with CSS animations and efficient JavaScript
2. **Accessibility**: All interactive elements have proper hover states and transitions
3. **SEO**: Update meta tags in the `<head>` section for better SEO
4. **Fonts**: Currently uses system fonts. You can add Google Fonts if desired

## 🎯 Next Steps

1. Add your personal information
2. Upload your projects and update content
3. Connect your social media accounts
4. Customize colors to match your brand
5. Test on different devices
6. Deploy to a hosting service (GitHub Pages, Netlify, Vercel, etc.)

## 📄 License

Feel free to use this template for your personal branding website!

## 🆘 Support

If you need help customizing the website, check the comments in the code files for guidance on each section.

---

**Enjoy building your personal brand! 🚀**

