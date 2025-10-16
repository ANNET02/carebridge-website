# Care Bridge - Elder Care Website

A sophisticated, premium healthcare website for Care Bridge, an elderly care service platform founded by 5 passionate PGDM students. The platform bridges the gap between families abroad and their elderly parents in Kerala, India, featuring a clean, minimal design inspired by Apple and Ferrari aesthetics.

## 🏠 Project Overview

Care Bridge is a technology-enabled healthcare platform founded by 5 PGDM students: Alwin Columban Lopez, Jojith George, Eric Chacko, N. K Sidarth, and Sidarth H Nair. The platform provides comprehensive medical and caretaking services for elderly parents, featuring a sophisticated, premium healthcare website with professional background imagery and minimal design principles.

## 🎯 Key Features

### Pages & Structure
- **Home Page** - Hero section with professional imagery, core values, service overview, testimonials, and CTA
- **About Us** - Mission, vision, founders' profiles, company story, and core values
- **Services** - Detailed medical and caretaking services with interactive tabs and professional backgrounds
- **Pricing** - Transparent pricing plans with currency toggle (INR/USD) and FAQ section
- **Testimonials** - Dedicated page showcasing customer testimonials
- **Contact** - Contact form, information, and WhatsApp integration

### Design & User Experience
- **Sophisticated Aesthetic** - Premium healthcare design with Apple/Ferrari-inspired minimalism
- **Professional Background Imagery** - Strategic use of healthcare images with perfect opacity balance
- **Responsive Design** - Mobile-first approach with tablet and desktop optimization
- **Modern UI/UX** - Clean, professional design with emotional warmth
- **Interactive Elements** - Smooth animations, hover effects, and transitions
- **Accessibility** - WCAG compliant with proper semantic HTML

### Technical Features
- **Mobile Navigation** - Hamburger menu for mobile devices
- **Service Tabs** - Interactive switching between medical and caretaking services
- **Currency Toggle** - Real-time price conversion between INR and USD
- **Form Validation** - Client-side validation with user feedback
- **FAQ Accordions** - Expandable FAQ sections
- **Testimonial Slider** - Auto-rotating customer testimonials

## 🛠️ Technologies Used

### Frontend
- **HTML5** - Semantic markup and accessibility
- **Tailwind CSS** - Utility-first CSS framework for rapid development
- **JavaScript (ES6+)** - Interactive functionality and DOM manipulation
- **Font Awesome** - Icon library for consistent iconography
- **Google Fonts** - Inter font family for modern, clean typography

### Design System
- **Color Palette**:
  - Primary: #1a1a1a (Deep Charcoal)
  - Secondary: #f8f9fa (Light Gray)
  - Accent: #007AFF (Professional Blue)
  - Gray Scale: 50-900 range for subtle variations

- **Typography**: Inter font family with weights 300-800
- **Spacing**: Tailwind's consistent spacing system
- **Components**: Modern card designs with rounded corners and subtle shadows
- **Background Images**: Professional healthcare imagery with strategic opacity and gradient overlays

## 📱 Responsive Design

The website is fully responsive across all device sizes:

- **Mobile** (320px - 768px): Single column layout, hamburger navigation
- **Tablet** (768px - 1024px): Two-column layouts, optimized spacing
- **Desktop** (1024px+): Multi-column layouts, full feature set

### Breakpoints
- Mobile: `@media (max-width: 768px)`
- Small Mobile: `@media (max-width: 480px)`

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for development)
- Git (for version control and GitHub hosting)

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. For development, use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

## 🌐 GitHub Hosting & Deployment

### Setting up GitHub Repository
1. **Create a new repository** on GitHub:
   - Repository name: `carebridge-website` (or your preferred name)
   - Description: "Sophisticated healthcare website for Care Bridge elderly care services"
   - Set to Public for GitHub Pages hosting

2. **Initialize and push to GitHub**:
   ```bash
   # Initialize git repository
   git init
   
   # Add all files
   git add .
   
   # Commit changes
   git commit -m "Initial commit: CareBridge healthcare website"
   
   # Add remote origin (replace with your GitHub username)
   git remote add origin https://github.com/YOUR_USERNAME/carebridge-website.git
   
   # Push to GitHub
   git push -u origin main
   ```

### GitHub Pages Deployment
1. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "Pages" section
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)

2. **Access your website**:
   - Your site will be available at: `https://YOUR_USERNAME.github.io/carebridge-website`
   - GitHub Pages typically takes 5-10 minutes to deploy

### Custom Domain (Optional)
1. **Add CNAME file**:
   ```bash
   echo "yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. **Configure DNS**:
   - Add CNAME record pointing to `YOUR_USERNAME.github.io`

### File Structure
```
elder care project/
├── index.html                    # Home page
├── about.html                    # About Us page with founders' profiles
├── services.html                 # Services page with interactive tabs
├── pricing.html                  # Pricing page with currency toggle
├── testimonials.html             # Testimonials page
├── contact.html                  # Contact page
├── styles.css                    # Main stylesheet
├── script.js                     # JavaScript functionality
├── images/                       # Professional healthcare images
│   ├── elderly-parent-care-768x513.png
│   ├── img1.jpeg
│   ├── img2.jpeg
│   ├── img3.jpeg
│   ├── img4.jpg
│   ├── img5.jpg
│   ├── img7.webp
│   ├── img8.webp
│   ├── Alwin.jpeg                # Founder profile
│   ├── jojithGeorge.jpeg         # Founder profile
│   ├── EricChacko.jpeg           # Founder profile
│   ├── NkSidharth.jpeg           # Founder profile
│   └── SidarthHNair.jpeg         # Founder profile
└── README.md                     # Project documentation
```

## 🎨 Design Guidelines

### Color Usage
- **Primary Charcoal (#1a1a1a)**: Headers, buttons, links, and primary text
- **Secondary Light Gray (#f8f9fa)**: Section backgrounds and cards
- **Accent Blue (#007AFF)**: Interactive elements and highlights
- **Background Images**: Professional healthcare imagery with strategic opacity
- **Text Dark (#1a1a1a)**: Primary text content
- **Text Light (#525252)**: Secondary text and descriptions

### Typography
- **Headings**: Inter font family with various weights (300-800)
- **Body Text**: Inter 400 (Regular) for readability
- **Buttons**: Inter 500-600 (Medium-Semi-bold) for emphasis

### Component Patterns
- **Cards**: Rounded corners (12px), subtle shadows, hover effects
- **Buttons**: Primary (filled), Secondary (outlined), with hover animations
- **Forms**: Clean inputs with focus states and validation feedback
- **Navigation**: Fixed header with smooth scrolling

## 🔧 Customization

### Adding New Pages
1. Create new HTML file following existing structure
2. Include navigation and footer from existing pages
3. Add page-specific styles to `styles.css`
4. Update navigation links in all pages

### Modifying Colors
Update CSS custom properties in `:root` selector:
```css
:root {
    --primary-color: #0077B6;
    --accent-color: #48C774;
    /* ... other variables */
}
```

### Adding Animations
Use the existing animation classes or create new ones:
```css
.fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.6s ease;
}
```

## 📊 Performance Optimizations

- **CSS Custom Properties** - Efficient theming and maintenance
- **Optimized Images** - Placeholder icons instead of heavy images
- **Minimal JavaScript** - Lightweight interactions
- **Efficient Selectors** - CSS performance best practices
- **Responsive Images** - Appropriate sizing for different devices

## ♿ Accessibility Features

- **Semantic HTML** - Proper heading hierarchy and landmarks
- **ARIA Labels** - Screen reader support for interactive elements
- **Keyboard Navigation** - Full keyboard accessibility
- **Color Contrast** - WCAG AA compliant color combinations
- **Focus Indicators** - Clear focus states for all interactive elements

## 🌐 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📈 Future Enhancements

- **Backend Integration** - Connect forms to server-side processing
- **User Authentication** - Login/signup functionality
- **Real-time Chat** - Live support integration
- **Multi-language Support** - English/Malayalam toggle
- **Progressive Web App** - Offline functionality and app-like experience

## 👥 Founders

Care Bridge was founded by 5 passionate PGDM students who came together to bridge the gap between families and elderly care:

- **Alwin Columban Lopez** - Co-Founder
- **Jojith George** - Co-Founder  
- **Eric Chacko** - Co-Founder
- **N. K Sidarth** - Co-Founder
- **Sidarth H Nair** - Co-Founder

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test across different devices and browsers
5. Submit a pull request

## 📄 License

This project is created for Care Bridge healthcare services. All rights reserved.

## 📞 Support

For technical support or questions about the website:
- Email: care@carebridge.in
- Phone: +91 XXXXX XXXXX
- WhatsApp: Available on contact page

## 🔗 Live Demo

Once deployed on GitHub Pages, your website will be available at:
`https://YOUR_USERNAME.github.io/carebridge-website`

---

**Care Bridge** - Because Distance Shouldn't Mean Disconnection.
