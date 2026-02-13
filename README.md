# Pipeline Surplus - Professional Website

A modern, SEO-optimized 5-page website for Pipeline Surplus LLC.

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, value props, products, why us, video section, CTA |
| About | `about.html` | Company story, mission/values, stats, team |
| Products | `products.html` | Detailed product categories with specs |
| Services | `services.html` | Buy from us / Sell to us with process steps |
| Contact | `contact.html` | Contact form, info, quick tips |

## Placeholders to Replace

Find and replace these placeholders throughout all files:

### Business Info
| Placeholder | Replace With |
|-------------|--------------|
| `[PHONE]` | Phone number (e.g., "(713) 555-1234") |
| `[EMAIL]` | Email address |
| `[ADDRESS]` | Street address |
| `[CITY, STATE ZIP]` | City, State ZIP |
| `[CITY]` | City name |
| `[STATE]` | State abbreviation |

### Stats & Numbers
| Placeholder | Replace With |
|-------------|--------------|
| `[XX]+` | Years in business |
| `[X]K+` | Products handled (thousands) |
| `$[X]M+` | Transaction volume (millions) |

### Social Media
| Placeholder | Replace With |
|-------------|--------------|
| `[FACEBOOK_URL]` | Facebook page URL |
| `[LINKEDIN_URL]` | LinkedIn company URL |
| `[INSTAGRAM_URL]` | Instagram profile URL |

### Form & Media
| Placeholder | Replace With |
|-------------|--------------|
| `[YOUR_FORM_ID]` | Formspree form ID |
| Video placeholders | Embed YouTube/Vimeo URLs |
| Image placeholders | Upload actual photos |

### Team (about.html)
| Placeholder | Replace With |
|-------------|--------------|
| `[Name]` | Team member name |
| `[Title]` | Job title |
| `[Photo]` | Profile photo |

## Design Features

- **Colors:** Deep blue (#0F4C81) + Orange accent (#F7931E)
- **Fonts:** Montserrat (headings) + Open Sans (body)
- **Responsive:** Mobile-first design
- **SEO:** Meta tags, schema.org markup, semantic HTML
- **Video Ready:** Placeholder sections for company videos

## Quick Customization

### Colors
Edit the Tailwind config in each file's `<script>` tag:
```javascript
colors: {
    primary: '#0F4C81',      // Main blue
    accent: '#F7931E',       // Orange
    dark: '#0D1B2A',         // Dark navy
}
```

### Adding Videos
Replace video placeholder divs with:
```html
<iframe class="w-full h-full" 
        src="https://www.youtube.com/embed/VIDEO_ID" 
        frameborder="0" 
        allowfullscreen>
</iframe>
```

### Contact Form
1. Create account at https://formspree.io
2. Create new form
3. Replace `[YOUR_FORM_ID]` with your form ID

## Deploy to Netlify

**Option 1: Drag & Drop**
1. Go to https://app.netlify.com
2. Drag this entire folder to deploy

**Option 2: GitHub + Netlify**
1. Push to GitHub repository
2. Connect repo to Netlify
3. Auto-deploys on every push

## File Structure

```
pipeline-surplus/
├── index.html      # Home page
├── about.html      # About page
├── products.html   # Products page
├── services.html   # Services page
├── contact.html    # Contact page
├── images/         # Add images here
├── css/            # Custom CSS (optional)
└── README.md       # This file
```

## SEO Notes

Each page includes:
- Unique title and meta description
- Canonical URL
- Open Graph tags for social sharing
- Schema.org structured data (home page)
- Semantic HTML structure
- Mobile-responsive design

---

Built by Max for Elizabeth Martinez / AcctCore
