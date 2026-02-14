# CryptoHub - Cryptocurrency & NFT News Portal

A professional, feature-rich cryptocurrency and NFT news portal with dual home pages, dark/light themes, RTL support, and comprehensive documentation.

## 🚀 Features

### Core Features
- **Dual Home Pages**: Two different home page layouts with dropdown navigation
  - Home Page 1: Cryptocurrency-focused with market overview
  - Home Page 2: NFT-focused with trending collections
- **Dark/Light Theme Toggle**: Seamless theme switching with localStorage persistence
- **RTL Support**: Full right-to-left language support with toggle button
- **Responsive Design**: Mobile-first approach, works on all devices
- **Professional UI**: Clean, modern interface with smooth animations

### Pages Included
1. **Home Pages**
   - index.html (Crypto-focused)
   - home2.html (NFT-focused)

2. **Main Pages**
   - features.html - Product features overview
   - pricing.html - Pricing plans (Free, Pro, Enterprise)
   - dashboard.html - User portfolio dashboard
   - documentation.html - Complete documentation

3. **Authentication**
   - login.html - Professional login page
   - signup.html - Registration with validation

4. **Resource Pages**
   - api-docs.html - API documentation
   - integration.html - Integration guides
   - changelog.html - Version history
   - status.html - System status
   - support.html - Customer support
   - blog.html - Blog/News section
   - faq.html - Frequently asked questions

5. **Legal Pages**
   - privacy.html - Privacy policy
   - terms.html - Terms of service
   - cookies.html - Cookie policy
   - disclaimer.html - Investment disclaimer
   - compliance.html - Regulatory compliance
   - security.html - Security practices

6. **Error Page**
   - 404.html - Custom 404 error page

### Footer Structure
- 4-column footer with:
  - Brand information & social links
  - Product links
  - Resource links
  - Legal links
- All footer links connect to separate pages
- Social media icons (Twitter, Facebook, LinkedIn, Telegram, Discord)

## 📁 Project Structure

```
crypto-nft-portal/
├── index.html              # Home Page 1 (Crypto focus)
├── home2.html              # Home Page 2 (NFT focus)
├── login.html              # Login page (no navbar/footer)
├── signup.html             # Signup page (no navbar/footer)
├── features.html           # Features page
├── pricing.html            # Pricing page
├── dashboard.html          # Dashboard page
├── documentation.html      # Documentation
├── api-docs.html          # API Documentation
├── integration.html        # Integration guides
├── changelog.html          # Changelog
├── status.html            # Status page
├── support.html           # Support page
├── blog.html              # Blog page
├── faq.html               # FAQ page
├── privacy.html           # Privacy policy
├── terms.html             # Terms of service
├── cookies.html           # Cookie policy
├── disclaimer.html        # Disclaimer
├── compliance.html        # Compliance
├── security.html          # Security
├── 404.html               # 404 error page
├── css/
│   ├── style.css          # Main stylesheet
│   └── auth.css           # Authentication pages stylesheet
├── js/
│   ├── main.js            # Main JavaScript
│   └── auth.js            # Authentication JavaScript
└── README.md              # This file
```

## 🎨 Design Features

### Color Scheme
- **Primary Color**: #3b82f6 (Blue)
- **Secondary Color**: #8b5cf6 (Purple)
- **Accent Color**: #10b981 (Green)
- Professional, non-gradient color palette

### Typography
- **Primary Font**: Outfit (Google Fonts)
- **Monospace Font**: JetBrains Mono
- Clean, readable, and professional

### Icons
- Font Awesome 6.4.0 (no emojis)
- SVG graphics for data visualization
- Custom dashboard previews

## 🌓 Theme System

### Light Theme
- Clean white backgrounds
- Subtle shadows
- High contrast text

### Dark Theme
- Dark navy backgrounds (#0f172a)
- Reduced eye strain
- All content visible and readable

### Theme Persistence
- Uses localStorage to remember user preference
- Automatic theme application on page load
- Smooth transitions between themes

## 🔄 RTL Support

- Complete right-to-left language support
- Toggle button in navigation
- Proper text alignment and layout reversal
- Persists across page navigation

## 🔐 Authentication Pages

### Login Page
- Email and password fields
- Remember me checkbox
- Forgot password link
- Social login options (Google, GitHub)
- Password visibility toggle
- No navbar or footer

### Signup Page
- First name and last name fields
- Email and password with confirmation
- Password strength indicator
- Terms acceptance checkbox
- Newsletter opt-in
- Social signup options
- No navbar or footer

### Features
- Form validation
- Password strength checker
- Error notifications
- Success messages
- Redirect to dashboard on success

## 📱 Responsive Design

### Breakpoints
- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

### Mobile Features
- Hamburger menu
- Touch-friendly buttons
- Optimized layouts
- Fast loading times

## 🚦 Getting Started

1. **Extract the ZIP file**
   ```bash
   unzip crypto-nft-portal.zip
   cd crypto-nft-portal
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     python -m http.server 8000
     # or
     npx serve
     ```

3. **Navigate the site**
   - Use the dropdown "Home" menu to switch between home pages
   - Toggle dark/light theme with the moon/sun icon
   - Toggle RTL with the alignment icon
   - Explore all pages via navigation and footer links

## 🎯 Navigation Structure

### Main Navigation
- **Home** (Dropdown)
  - Home Page 1
  - Home Page 2
- **Features**
- **Pricing**
- **Dashboard**
- **Docs**

### Right Side Actions
- Theme Toggle (Light/Dark)
- RTL Toggle
- Login Button
- Sign Up Button (Primary CTA)

### Footer Navigation
- **Product**: Features, Pricing, Dashboard, Integration, Changelog, Status
- **Resources**: Documentation, API Docs, Support, Blog, FAQ, 404 Page
- **Legal**: Privacy, Terms, Cookies, Disclaimer, Compliance, Security

## ✨ Key Highlights

### Content Rich
- No empty spaces - all pages have substantial content
- Relevant images and graphics
- Professional copywriting
- Clear value propositions

### Professional Quality
- Clean HTML structure
- Semantic markup
- CSS variables for easy customization
- Modular JavaScript
- Accessibility considerations
- SEO-friendly structure

### User Experience
- Fast loading
- Smooth animations
- Intuitive navigation
- Clear call-to-actions
- Consistent design language

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css` and `css/auth.css`:
```css
:root {
    --primary-color: #3b82f6;
    --secondary-color: #8b5cf6;
    --accent-color: #10b981;
    /* ... more variables */
}
```

### Content
- All text content is easily editable in HTML files
- Images use SVG placeholders - replace with actual images
- Footer links can be updated in each HTML file

### Fonts
- Change Google Fonts import in CSS files
- Update `--font-primary` variable

## 📄 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Technical Details

### Technologies Used
- HTML5
- CSS3 (Custom Properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts

### Features Implemented
- CSS Grid layouts
- Flexbox for components
- CSS animations
- Local storage for preferences
- Form validation
- Responsive images
- Mobile-first design

## 📝 Notes

- Login and Signup pages intentionally have no navbar/footer for focused authentication experience
- "Get Started" buttons on home pages redirect to login.html
- All footer links are functional and lead to actual pages
- 404 page accessible via footer "Resources" section
- Theme and RTL preferences persist across page navigation

## 🎓 Best Practices

- Semantic HTML5 elements
- Accessibility attributes (aria-labels)
- Mobile-first responsive design
- Progressive enhancement
- Clean, commented code
- Consistent naming conventions

## 📞 Support

For questions or issues, refer to the support.html page or contact via the footer social links.

## 📜 License

This project is a frontend template for educational and commercial use.

---

**Built with ❤️ for CryptoHub - Professional Cryptocurrency & NFT Portal**
