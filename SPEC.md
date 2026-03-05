# Photo Memory Gallery - Specification

## 1. Project Overview
- **Project Name**: Galeri Kenangan Foto
- **Type**: Single-page photo gallery website
- **Core Functionality**: A beautiful, aesthetic photo gallery to display and showcase memories through photographs
- **Target Users**: Anyone who wants to display their precious photo memories in an elegant way

## 2. UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo and menu
- **Hero Section**: Full-width banner with title and subtitle
- **Gallery Section**: Masonry/grid layout for photos
- **Footer**: Simple footer with copyright

### Responsive Breakpoints
- Mobile: < 768px (2 columns)
- Tablet: 768px - 1024px (3 columns)
- Desktop: > 1024px (4 columns)

### Visual Design

#### Color Palette
- **Background**: #0a0a0a (deep black)
- **Surface**: #141414 (card background)
- **Primary Accent**: #e8c4a0 (warm gold/champagne)
- **Secondary Accent**: #a0d8e8 (soft blue)
- **Text Primary**: #f5f5f5 (off-white)
- **Text Secondary**: #888888 (muted gray)

#### Typography
- **Heading Font**: "Playfair Display", serif (elegant, classic)
- **Body Font**: "Quicksand", sans-serif (modern, clean)
- **Title Size**: 3.5rem (hero), 2rem (section)
- **Body Size**: 1rem

#### Spacing System
- Section padding: 80px vertical
- Card gap: 20px
- Container max-width: 1400px

#### Visual Effects
- Subtle gradient overlay on hero
- Hover scale effect on photos (1.05x)
- Smooth fade-in animations on scroll
- Soft box shadows on cards
- Glassmorphism effect on header

### Components

#### Header
- Logo text on left
- Navigation links on right (Home, Gallery, About)
- Transparent background with blur effect
- Becomes solid on scroll

#### Hero Section
- Full viewport height
- Background: subtle animated gradient
- Centered title with typewriter effect
- Subtitle with fade-in animation
- Scroll down indicator

#### Gallery Grid
- Masonry-style layout
- Each photo card has:
  - Rounded corners (12px)
  - Hover overlay with photo title
  - Smooth zoom effect on hover
  - Click to open lightbox

#### Lightbox Modal
- Full-screen overlay
- Centered large image
- Close button (X)
- Navigation arrows (prev/next)
- Image counter
- Keyboard navigation support (ESC, arrows)

#### Footer
- Centered text
- Social media icons (optional)
- Subtle top border

## 3. Functionality Specification

### Core Features
1. **Photo Display**: Show photos in responsive grid
2. **Lightbox View**: Click photo to view in full size
3. **Navigation**: Navigate between photos in lightbox
4. **Keyboard Support**: ESC to close, arrows to navigate
5. **Scroll Animations**: Photos fade in as user scrolls

### User Interactions
- Hover on photo: Show overlay with title, slight zoom
- Click photo: Open lightbox
- Click outside lightbox: Close lightbox
- Click arrows: Navigate photos
- Scroll: Trigger fade-in animations

### Sample Photos
- Use placeholder images from picsum.photos
- 12 sample photos with different sizes for masonry effect

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Header is fixed and has glassmorphism effect
- [ ] Hero section fills viewport with elegant typography
- [ ] Gallery displays in responsive grid
- [ ] Photos have hover effects
- [ ] Lightbox opens and closes smoothly
- [ ] Animations are smooth (60fps)
- [ ] Design is consistent across all sections

### Functional Checkpoints
- [ ] All photos load correctly
- [ ] Lightbox navigation works
- [ ] Keyboard navigation works
- [ ] Responsive on all screen sizes
- [ ] No console errors
