# Design Guidelines: Task Management Dashboard

## Design Approach
**System-Based Approach** drawing inspiration from modern productivity tools (Linear, Notion, Asana) with emphasis on clarity, efficiency, and professional polish. This is a function-first application where usability and information hierarchy drive design decisions.

## Typography System
- **Primary Font**: Inter (Google Fonts) for interface elements
- **Headings**: Font weights 600-700, sizes ranging from text-3xl (hero) to text-sm (labels)
- **Body Text**: Font weight 400-500, text-base for content, text-sm for secondary information
- **Code/Monospace**: JetBrains Mono for tokens, IDs, or technical data display

## Layout & Spacing Framework
Use Tailwind spacing units: **2, 3, 4, 6, 8, 12, 16** for consistent rhythm
- Component padding: p-4 to p-6
- Section spacing: py-8 to py-12
- Card gaps: gap-4 to gap-6
- Container max-width: max-w-7xl for main content areas

## Page Structures

### Landing/Marketing Page (Public)
**Hero Section** (h-screen or min-h-[600px]):
- Large hero image showing a clean, modern dashboard interface mockup
- Centered headline + subheadline overlay with blurred-background buttons
- Primary CTA: "Get Started" | Secondary CTA: "View Demo"

**Features Grid** (3-column on desktop, stacked mobile):
- Feature cards with icon, title, and 2-3 line description
- Icons from Heroicons (outline style)
- Features: "Secure Authentication", "Task Management", "Real-time Updates", "Search & Filter", "User Profiles", "Responsive Design"

**Preview Section**:
- Screenshot/mockup of the dashboard interface
- Callouts highlighting key features with leader lines

**CTA Footer Section**:
- Centered message with signup prompt
- Quick links to GitHub repo and documentation

### Authentication Pages
**Layout**: Centered card (max-w-md) on minimal background
- Split view option: Left side = branding/image, Right side = form (on desktop)
- Form fields with proper spacing (space-y-4)
- Clear validation messages below each field
- "Forgot Password?" and "Don't have an account?" links
- Social proof: "Join 1,000+ users" badge if applicable

### Dashboard Layout
**Structure**: Sidebar + Main Content
- **Sidebar** (w-64, fixed):
  - Logo/brand at top
  - User profile card with avatar, name, role
  - Navigation menu with icons (Dashboard, Tasks, Profile, Settings)
  - Logout button at bottom
  
- **Main Content Area**:
  - Top bar: Page title + action buttons (right-aligned)
  - Breadcrumbs for navigation context
  - Content cards with shadow and rounded corners (rounded-lg, shadow-sm)

### Task Management Interface
**Top Controls**:
- Search bar (prominent, w-full md:w-96)
- Filter dropdowns (Status, Priority, Date)
- "Create Task" primary button (right-aligned)

**Task Display**:
- **List View**: Table with columns (Task Name, Status, Priority, Due Date, Actions)
  - Alternating row backgrounds for readability
  - Hover states on rows
  - Action icons (Edit, Delete) on right
  
- **Card View** (alternative): Grid of task cards (grid-cols-1 md:grid-cols-2 lg:grid-cols-3)
  - Each card shows task title, description preview, metadata badges
  - Status indicator (border accent or badge)

### Forms (Create/Edit)
**Modal or Dedicated Page**:
- Form width: max-w-2xl
- Field groups with labels above inputs
- Input styling: border-2 focus:border-primary focus:ring-2
- Required field indicators (asterisk)
- Character counters for text areas
- Inline validation with icons (check/error)
- Action buttons: Cancel (secondary) | Save (primary)

### User Profile Page
**Two-column layout**:
- Left: Profile card with avatar, name, email, join date
- Right: Editable form for name, email, bio
- Password change section (separate card below)

## Component Library

### Cards
- Background: white/neutral
- Border: border border-gray-200
- Padding: p-6
- Rounded corners: rounded-lg
- Shadow: shadow-sm hover:shadow-md transition

### Buttons
- **Primary**: Solid fill, medium weight, px-6 py-2.5, rounded-lg
- **Secondary**: Outline style with border-2
- **Danger**: For delete actions
- All buttons: Text size text-sm font-medium

### Form Inputs
- Height: h-10 to h-12
- Padding: px-4
- Border: border-2 with focus states
- Rounded: rounded-lg
- Error state: border-red-500 with error message below

### Badges/Tags
- Small, rounded-full pills
- Status badges: Success (green), Warning (yellow), Error (red), Info (blue)
- Size: px-3 py-1 text-xs

### Tables
- Striped rows or hover highlighting
- Header: bg-gray-50 with font-semibold
- Borders: border-b between rows
- Responsive: Horizontal scroll on mobile

### Loading States
- Skeleton screens for data loading
- Spinner for actions
- Disabled state for forms during submission

## Images

**Hero Image** (Landing Page):
- Clean, modern dashboard screenshot or abstract illustration
- Dimensions: 1920x1080 minimum
- Placement: Full-width hero background with overlay gradient

**Dashboard Preview** (Marketing):
- Actual application screenshot showing task list
- Placement: Features section, centered, with shadow and border

**Profile Avatars**:
- Circular, 40px to 128px depending on context
- Fallback: Initials on colored background

## Navigation Patterns
- **Public**: Top navbar with logo, features link, login/signup buttons
- **Authenticated**: Persistent sidebar with collapsible option on mobile
- **Mobile**: Hamburger menu triggering sidebar overlay

## Empty States
- Centered icon + message + action button
- Examples: "No tasks yet. Create your first task!"
- Illustration or large icon above text

## Accessibility & Interactions
- Focus indicators on all interactive elements (ring-2)
- Keyboard navigation support
- ARIA labels for icon-only buttons
- Minimum touch target: 44px × 44px
- Consistent hover states: opacity change or slight elevation

## Animation Guidance
**Minimal, purposeful animations only**:
- Page transitions: Subtle fade
- Modal appearance: Scale + fade
- Toast notifications: Slide from top/bottom
- Button interactions: Background color transition
- No complex scroll-triggered animations

This design prioritizes clarity, efficiency, and professional polish suitable for a developer portfolio piece while maintaining modern aesthetics.