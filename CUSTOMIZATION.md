# Customization Guide

Complete guide to customizing your Terminal Portfolio Template.

## Table of Contents

1. [Quick Start Checklist](#quick-start-checklist)
2. [Personal Branding](#personal-branding)
3. [Color Schemes](#color-schemes)
4. [Content](#content)
5. [Animations](#animations)
6. [Advanced Customization](#advanced-customization)

## Quick Start Checklist

- [ ] Update name in Hero section
- [ ] Update services in Services section
- [ ] Add your projects to Portfolio
- [ ] Update tech stack and skill levels
- [ ] Update contact information
- [ ] Replace favicon and metadata
- [ ] Customize colors (optional)
- [ ] Add Google Analytics (optional)

## Personal Branding

### 1. Update Name and Tagline

**File:** `components/Hero.tsx`

```tsx
const fullText = "Your Name Here";
const subtitle = "// Your personal tagline or description";
```

### 2. Update Metadata

**File:** `app/layout.tsx`

```tsx
export const metadata: Metadata = {
  title: "Your Name | Portfolio",
  description: "Your professional description here",
  keywords: ["developer", "your", "keywords"],
};
```

### 3. Update Favicon

Replace files in `/public`:
- `favicon.ico`
- `apple-touch-icon.png`
- `favicon-32x32.png`
- `favicon-16x16.png`

Generate favicons at: [favicon.io](https://favicon.io)

## Color Schemes

### Preset Color Schemes

#### 1. Classic Matrix (Default)
```ts
'terminal': {
  'green': '#00ff41',
  'blue': '#00b4d8',
  'purple': '#bd93f9',
}
```

#### 2. Cyberpunk Blue
```ts
'terminal': {
  'green': '#00d4ff',
  'blue': '#0091ff',
  'purple': '#7c3aed',
}
```

#### 3. Neon Pink
```ts
'terminal': {
  'green': '#ff10f0',
  'blue': '#ff006e',
  'purple': '#8338ec',
}
```

#### 4. Hacker Green
```ts
'terminal': {
  'green': '#39ff14',
  'blue': '#00ff9f',
  'purple': '#00d9ff',
}
```

#### 5. Retro Orange
```ts
'terminal': {
  'green': '#ff9500',
  'blue': '#ff6b35',
  'purple': '#f72585',
}
```

### How to Apply

**File:** `tailwind.config.ts`

```ts
colors: {
  'terminal': {
    'black': '#0d1117',
    'dark': '#161b22',
    'gray': '#8b949e',
    'light': '#c9d1d9',
    'green': '#00ff41',  // Change these
    'blue': '#00b4d8',   // Change these
    'purple': '#bd93f9', // Change these
  },
}
```

## Content

### Services Section

**File:** `components/Services.tsx`

```tsx
const services = [
  {
    title: "Web Development",
    icon: "🌐",
    description: "Your service description",
    code: `function yourCode() {
  // Show off your expertise
  return "awesome";
}`,
  },
  // Add more services...
];
```

**Icon Options:**
- 🌐 Web Development
- 📱 Mobile Apps
- ⚡ APIs
- ☁️ Cloud
- 🎨 Design
- 💡 Consulting
- 🔒 Security
- 📊 Data Science
- 🤖 AI/ML
- 🎮 Game Dev

### Portfolio Section

**File:** `components/Portfolio.tsx`

```tsx
const projects = [
  {
    title: "Project Name",
    category: "Category",
    description: "Brief project description (1-2 sentences)",
    tech: ["React", "Node.js", "MongoDB"],
    features: [
      "Key feature 1",
      "Key feature 2",
      "Key feature 3",
      "Key feature 4"
    ],
    color: "from-blue-500 to-cyan-500",
  },
];
```

**Gradient Options:**
- `"from-red-500 to-orange-500"` - Red/Orange
- `"from-blue-500 to-cyan-500"` - Blue/Cyan
- `"from-purple-500 to-pink-500"` - Purple/Pink
- `"from-green-500 to-emerald-500"` - Green/Emerald
- `"from-yellow-500 to-orange-500"` - Yellow/Orange
- `"from-indigo-500 to-purple-500"` - Indigo/Purple

### Process Section

**File:** `components/Process.tsx`

Customize your workflow steps:

```tsx
const processSteps = [
  {
    step: "01",
    title: "Your Step Title",
    description: "Description of this step in your process",
    icon: "🎯",
    code: `// Relevant code snippet`,
  },
];
```

### Tech Stack

**File:** `components/TechStack.tsx`

```tsx
const techCategories = [
  {
    category: "Frontend",
    technologies: [
      { name: "React", level: 95 },      // 0-100
      { name: "TypeScript", level: 90 },
      // Add your technologies
    ],
  },
  {
    category: "Backend",
    technologies: [
      { name: "Node.js", level: 85 },
      // Add your technologies
    ],
  },
];
```

**Skill Level Guide:**
- 90-100: Expert/Master
- 75-89: Advanced/Proficient
- 60-74: Intermediate
- 40-59: Basic/Learning
- 0-39: Beginner

### Contact Section

**File:** `components/Contact.tsx`

Update your contact details:

```tsx
// Email
<p className="text-terminal-light">your@email.com</p>

// Availability
<p className="text-terminal-light">Your availability here</p>

// Project Minimum
<p className="text-terminal-light">Your starting rate</p>
```

## Animations

### Typewriter Speed

**File:** `components/Hero.tsx`

```tsx
}, 150); // Change number (ms per character)
// Lower = faster, Higher = slower
```

### Scroll Animation Timing

**File:** Components with `useInView`

```tsx
transition={{ duration: 0.6, delay: index * 0.1 }}
//             ^^^^^^^^^^^       ^^^^^^^^^^^^^^
//             Speed             Stagger delay
```

### Matrix Rain Customization

**File:** `components/MatrixRain.tsx`

```tsx
// Speed (lower = faster)
const interval = setInterval(draw, 33); // 33ms = ~30fps

// Character density
const columns = canvas.width / fontSize; // Adjust fontSize

// Color
ctx.fillStyle = `rgba(0, 255, 65, ${opacity})`; // Change RGB
```

## Advanced Customization

### Add New Section

1. Create component in `/components/YourSection.tsx`
2. Import in `app/page.tsx`:

```tsx
import YourSection from "@/components/YourSection";

export default function Home() {
  return (
    <main>
      <Hero />
      <YourSection /> {/* Add here */}
      <Services />
      {/* ... */}
    </main>
  );
}
```

### Add Analytics

#### Google Analytics

1. Install package:
```bash
npm install @next/third-parties
```

2. Add to `app/layout.tsx`:

```tsx
import { GoogleAnalytics } from '@next/third-parties/google'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <GoogleAnalytics gaId="G-XXXXXXXXXX" />
      </body>
    </html>
  )
}
```

### Add Contact Form Backend

#### Using Formspree

1. Sign up at [Formspree.io](https://formspree.io)
2. Update `components/Contact.tsx`:

```tsx
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();

  const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
  });

  if (response.ok) {
    alert('Message sent!');
  }
};
```

### Custom Fonts

1. Add font files to `/public/fonts/`
2. Update `app/globals.css`:

```css
@font-face {
  font-family: 'YourFont';
  src: url('/fonts/your-font.woff2') format('woff2');
}

body {
  font-family: 'YourFont', sans-serif;
}
```

### Environment Variables

Create `.env.local`:

```env
NEXT_PUBLIC_SITE_URL=https://yoursite.com
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
CONTACT_EMAIL=your@email.com
```

Access in code:

```tsx
const siteUrl = process.env.NEXT_PUBLIC_SITE_URL;
```

## Need Help?

- 📖 [Main README](./README.md)
- 🐛 [Report Issues](https://github.com/TerminalBlank/terminal-portfolio-template/issues)
- 💬 [Ask Questions](https://github.com/TerminalBlank/terminal-portfolio-template/discussions)
- 📧 Email: hello@terminalblank.com

---

**Happy Customizing! 🎨**
