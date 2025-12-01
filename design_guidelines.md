# Design Guidelines: Image-to-SVG Converter Application

## Design Approach

**Hybrid Approach**: Combining utility-focused efficiency with visual-rich presentation
- Primary reference: Linear (clean, professional utility) + Figma (design tool aesthetics)
- Foundation: Modern design system with custom image processing components
- Focus: Clear workflow visualization, professional presentation, immediate visual feedback

## Core Design Principles

1. **Workflow Clarity**: Visual progression through upload → process → compare → download
2. **Instant Feedback**: Real-time preview and processing state visualization
3. **Professional Precision**: Clean layouts emphasizing the quality of output
4. **Effortless Interaction**: Drag-and-drop first, minimal clicks to completion

## Typography System

**Font Stack**: Inter or DM Sans via Google Fonts CDN

**Hierarchy**:
- Hero/Page Title: 2.5rem (40px), font-weight 700, tracking tight
- Section Headers: 1.5rem (24px), font-weight 600
- Component Labels: 0.875rem (14px), font-weight 500, uppercase, tracking wide
- Body Text: 1rem (16px), font-weight 400, line-height 1.6
- Captions/Meta: 0.75rem (12px), font-weight 400

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 8, 12, 16, 24
- Component padding: p-8
- Section spacing: space-y-12 or space-y-16
- Grid gaps: gap-8
- Button padding: px-8 py-4

**Container Strategy**:
- Max-width: max-w-7xl (1280px) for main content
- Upload/preview zones: Full-width within container
- Comparison view: Two-column grid with gap-8

## Component Library

### 1. Upload Zone
**Primary interaction point - hero position**
- Large, prominent drop area (min-height: 400px on desktop, 300px mobile)
- Dashed border treatment indicating drop target
- Center-aligned icon (upload cloud/image icon from Heroicons)
- Clear instruction text: "Drag and drop your image here"
- Secondary action: "or click to browse" as subtle link below
- Accepted formats displayed: "Supports PNG, JPG, JPEG"
- File size limit notice: "Max 5MB per file"
- Responsive: Full-width on mobile, centered with max-w-3xl on desktop

### 2. Image Preview Card
**Displays uploaded original image**
- Card container with subtle border, rounded corners (rounded-xl)
- Image thumbnail centered within card
- Metadata row below image:
  - Filename (truncated with ellipsis)
  - Dimensions (e.g., "1920 × 1080")
  - File size
- Remove/replace button in top-right corner
- Padding: p-6

### 3. Processing State Overlay
**Full-screen or section overlay during conversion**
- Semi-transparent backdrop
- Centered content card (max-w-md)
- Animated spinner (from Heroicons - rotating icon)
- Status text: "Processing your image..."
- Progress indicator: "Removing background..." / "Generating SVG..."
- Cannot be dismissed while processing

### 4. Comparison View
**Side-by-side display of original vs. processed**
- Two-column grid (grid-cols-1 md:grid-cols-2)
- Equal height columns
- Each column:
  - Label above: "Original" / "Processed SVG"
  - Image/SVG display area (aspect-ratio preserved)
  - Border container around each view
- Toggle view mode option: Side-by-side / Overlay slider / Full screen
- Dimensions displayed for each
- Padding between: gap-8

### 5. Download Section
**Action area after successful processing**
- Prominent primary button: "Download SVG" (large, full-width on mobile)
- File info displayed: Generated filename, final size (in KB)
- Secondary actions in button group:
  - "Process Another Image"
  - "View SVG Code" (opens modal with code preview)
- Spacing: mt-8

### 6. Error State Card
**Displayed when processing fails**
- Alert-style card with icon (warning triangle from Heroicons)
- Error message in clear language
- Specific issues called out:
  - "Image exceeds 5MB limit"
  - "SVG output too large (>700KB)"
  - "Processing failed - please try again"
- Suggested actions: "Try a smaller image" / "Retry"
- Dismissible with close button

## Navigation

**Minimal header**:
- Logo/app name (left-aligned, font-weight 700)
- Optional: "How it Works" / "About" links (right-aligned)
- Height: h-16
- Border-bottom separator

## Application Layout Structure

**Single-page workflow**:

1. **Header** (fixed top, h-16)
2. **Hero/Upload Section** (when no image uploaded)
   - py-24 on desktop, py-12 on mobile
   - Centered content with max-w-3xl
3. **Processing Section** (replaces hero after upload)
   - Upload preview card
   - Process button (large, centered)
   - Technical settings (collapsed by default - advanced users)
4. **Results Section** (appears after processing)
   - Comparison view
   - Download section
   - Success message
5. **Footer** (minimal)
   - Centered, py-8
   - Small text with credits/links

## Responsive Behavior

**Mobile (< 768px)**:
- Stack all content vertically
- Upload zone: Full-width, reduced height (300px)
- Comparison view: Vertical stack, not side-by-side
- Buttons: Full-width
- Reduced spacing (py-8 instead of py-16)

**Tablet (768px - 1024px)**:
- Begin two-column layouts for comparison
- Maintain comfortable spacing
- Upload zone at comfortable size

**Desktop (> 1024px)**:
- Full side-by-side comparison
- Generous spacing and padding
- Max-width containers for optimal reading

## Interactions

**Drag and Drop**:
- Visual feedback on drag-over (border highlight, opacity shift)
- Smooth transition on drop (image appears with fade-in)

**Button States** (library handles hover/active):
- Use standard button component
- Primary action: Solid background
- Secondary action: Ghost/outline style
- Disabled state: Reduced opacity, no pointer

**Loading States**:
- Skeleton loaders for image previews
- Spinner animations during processing
- Smooth transitions between states (fade, slide-up)

## Images

**Hero Section**: No background image - focus on upload zone as primary visual
**Upload Zone**: Icon-based (upload icon from Heroicons)
**Preview Areas**: User-uploaded images and generated SVGs displayed in cards
**Empty States**: Illustration icon for "no file selected" state

## Accessibility

- ARIA labels on all interactive elements
- Focus states visible on all controls
- Keyboard navigation support (Tab, Enter, Escape)
- Alt text for all images/icons
- Error messages associated with form controls
- Screen reader announcements for processing states