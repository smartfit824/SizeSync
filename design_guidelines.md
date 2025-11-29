# SizeSync Design Guidelines

## Design Approach
**Monochromatic Minimalism with Data Clarity**
- Clean, elegant monochromatic theme focused on data precision and clarity
- Light gray/off-white backgrounds with pure white cards
- Dark gray/near-black text for maximum readability
- Strategic use of color only for status indicators (green for success, orange/red for warnings)
- Inspired by modern data-heavy interfaces like Stripe and Linear

## Core Color System

### Base Colors
**Backgrounds**:
- Page background: Light gray/off-white (`#F7F8FA` / `hsl(220 10% 97%)`)
- Card background: Pure white (`#FFFFFF` / `hsl(0 0% 100%)`)
- Subtle accents: Lighter gray (`#F3F4F6` / `hsl(220 10% 96%)`)

**Text Colors**:
- Primary text: Dark gray/near-black (`#1F2937` / `hsl(218 24% 18%)`)
- Secondary text: Medium gray (`#6B7280` / `hsl(220 9% 46%)`)
- Tertiary/metadata: Light gray (`#9CA3AF` / `hsl(220 9% 65%)`)

**Borders & Dividers**:
- Subtle borders: `#E5E7EB` (hsl(220 13% 91%))
- Strong borders: `#D1D5DB` (hsl(220 13% 84%))

### Status Colors
**Success/Perfect Match**:
- Background: `#ECFDF5` (green-50)
- Border: `#6EE7B7` (green-300)
- Text: `#047857` (green-700)
- Badge: `#10B981` (green-500)

**Warning/Loose Fit**:
- Background: `#FEF3C7` (amber-100)
- Border: `#FCD34D` (amber-300)
- Text: `#B45309` (amber-700)
- Badge: `#F59E0B` (amber-500)

**Error/Tight Fit**:
- Background: `#FEE2E2` (red-100)
- Border: `#FCA5A5` (red-300)
- Text: `#B91C1C` (red-700)
- Badge: `#EF4444` (red-500)

**Info/Good Fit**:
- Background: `#E0E7FF` (indigo-100)
- Border: `#A5B4FC` (indigo-300)
- Text: `#4338CA` (indigo-700)
- Badge: `#6366F1` (indigo-500)

## Core Design Elements

### Typography
**Font Family**: Inter from Google Fonts
- Headings: Inter Bold (font-weight: 700)
  - H1: text-3xl lg:text-4xl
  - H2: text-2xl lg:text-3xl
  - H3: text-xl lg:text-2xl
  - H4: text-lg lg:text-xl
- Body Text: Inter Regular (font-weight: 400)
  - Large: text-base
  - Base: text-sm
  - Small: text-xs
- Labels/Metadata: Inter Medium (font-weight: 500), text-sm
- Numbers/Measurements: Inter SemiBold (font-weight: 600) for emphasis

### Layout System
**Spacing Primitives**: Tailwind units of 2, 3, 4, 6, 8, 12, 16
- Card padding: p-4 md:p-6
- Section spacing: py-8 md:py-12
- Input field spacing: space-y-3
- Button spacing: px-4 py-2.5
- Grid gaps: gap-3 md:gap-4

**Container Strategy**:
- Main container: max-w-7xl mx-auto px-4 md:px-6
- Form containers: max-w-2xl mx-auto
- Dashboard grid: max-w-6xl mx-auto
- Clean white/gray backgrounds with contained content

### Visual Treatment

**Card Styling**:
- Background: Pure white (`bg-white`)
- Border: Subtle gray border (`border border-gray-200`)
- Shadow: Soft shadow (`shadow-sm`)
- Corners: `rounded-lg` (8px radius)
- All data containers, forms, and result displays use this treatment

**Elevation Hierarchy**:
- Level 0 (page): Light gray background
- Level 1 (cards): White with subtle shadow
- Level 2 (modals/dialogs): White with stronger shadow
- Level 3 (tooltips/dropdowns): White with strong shadow

## Component Library

### Navigation & Headers
**Top Navigation Bar**:
- White background with subtle bottom border
- Logo (left), language switcher (right)
- Height: h-14 md:h-16
- Shadow: `shadow-sm` for subtle elevation

### Form Components
**Input Fields**:
- Background: `bg-white`
- Border: `border border-gray-300 focus:border-gray-900 focus:ring-1 focus:ring-gray-900`
- Padding: px-3 py-2
- Rounded: rounded-md
- Text color: Dark gray with placeholder at medium gray

**Measurement Input Grid**:
- 2-column grid on desktop (grid-cols-1 md:grid-cols-2)
- Each field labeled with measurement unit
- Clean borders separating fields

**File Upload Zone**:
- Dashed border: `border-2 border-dashed border-gray-300`
- Medium drop area: min-h-40
- Center-aligned icon (upload) + instructional text
- Hover state: border-gray-400 with subtle bg-gray-50

### Progress Stepper
**4-Step Journey Indicator**:
- Horizontal stepper on all sizes
- Completed steps: Solid circle with checkmark, green fill
- Current step: Outlined circle with ring, larger scale, gray-900 border
- Upcoming steps: Outlined circle, gray-300 border
- Connecting lines: gray-200 between steps
- Step labels below circles

### Card Layouts

**Feature/Benefit Cards** (Welcome page):
- 3-column grid: grid-cols-1 md:grid-cols-3
- Icon at top (size: w-10 h-10) in light gray circle
- Title + description below
- Hover: subtle shadow increase

**Clothing Category Cards**:
- 3-column grid: grid-cols-2 md:grid-cols-3
- Icon representation (w-16 h-16) in light gray background
- Category name below
- Active state: border-gray-900 with ring-2
- Interactive with cursor-pointer

**Size Recommendation Result Display**:
- **Top Section**: 
  - Large recommended size badge (e.g., "L") - text-6xl font-bold
  - Confidence level badge with color coding (Perfect=green, Good=indigo, Loose=amber)
  - Overall match score percentage with progress bar
- **Comparison Table**: 
  - Individual measurement cards showing:
    - Your Measurement
    - Size Chart value
    - Difference (±)
    - Status badge (Perfect/Loose/Tight)
  - Grid layout: 2-column on desktop
- **Size Comparison Grid**:
  - Show all sizes (S, M, L, XL, XXL) with match percentages
  - Highlight recommended size with green background
  - Display percentage score for each size

### Buttons
**Primary Actions**:
- Dark background: `bg-gray-900 hover:bg-gray-800`
- White text: `text-white`
- Padding: px-4 py-2.5
- Rounded: rounded-md
- Font: font-medium text-sm
- Shadow: shadow-sm
- Hover: Slight opacity change

**Secondary Actions**:
- White background: `bg-white hover:bg-gray-50`
- Dark border: `border border-gray-300`
- Dark text: `text-gray-700`
- Same sizing as primary

**Icon Buttons**:
- Square or circular: p-2 rounded-md
- Light gray background on hover
- Icon size: w-5 h-5

### Status Badges
**Confidence/Status Indicators**:
- Perfect: Green badge with white text
- Good: Indigo badge with white text
- Loose: Amber badge with white text
- Tight: Red badge with white text
- Rounded: `rounded-full px-3 py-1 text-xs font-medium`

### Dashboard Components

**Measurement Wallet Display**:
- Large card showcasing Wallet ID as unique identifier
- Measurement summary grid (2x2 grid of key measurements)
- Copy button prominently placed
- Last updated timestamp in gray-500

**History List**:
- List with subtle dividers
- Each entry: Date stamp | Clothing type | Size
- White card per entry with border
- Delete action on hover

**Quick Actions Panel**:
- Prominent "Get Size Recommendation" CTA
- Secondary options: View Wallet, Edit Profile, View History
- Icon + label layout in grid

### Data Visualization

**Measurement Comparison Cards**:
- Individual card for each relevant measurement
- Clear labels: "Your Measurement" vs "Size Chart"
- Difference shown with ± indicator
- Color-coded status badge
- Clean table-like structure

**Size Comparison Grid**:
- Grid showing all available sizes
- Each cell shows size letter and match percentage
- Recommended size highlighted with green background
- Other sizes shown with white background and gray border
- Responsive: Scroll on mobile if needed

**Match Percentage Display**:
- Large percentage number
- Progress bar with gray background and green fill
- Size proportional to importance

### Icons
**Icon Library**: Lucide React
- Measurement icons: Ruler, User, Scale
- Clothing icons: Shirt, PantsIcon (if available, otherwise use generic)
- Action icons: Upload, Share2, Check, X
- Navigation icons: ChevronRight, Menu, Globe
- Consistent stroke-width: 2

## Animations
**Minimal, Purpose-Driven Animations**:
- Page transitions: Simple fade (duration-200)
- Card hover: Subtle shadow increase (transition-shadow duration-200)
- Focus states: Ring appears smoothly (transition-all duration-150)
- Success states: Checkmark with simple scale (duration-200)

**NO**: Excessive animations, parallax, or decorative motion

## Responsive Behavior
**Breakpoints**:
- Mobile: Default (< 768px) - Single column, stacked cards
- Tablet: md (768px+) - 2-column grids
- Desktop: lg (1024px+) - 3-column grids where appropriate

**Mobile-Specific**:
- Full-width form inputs
- Stacked measurement comparison cards
- Simplified navigation

## Contextual Measurement Filtering

### Clothing Type Context
Different clothing types require different measurements for accurate sizing:

**Shirts/T-Shirts**:
- Primary: Chest, Shoulder Width
- Secondary: Arm Length
- Not needed: Hip, Leg Length

**Dresses**:
- Primary: Chest, Waist, Hip
- Secondary: Shoulder Width
- Not needed: Leg Length

**Pants/Trousers**:
- Primary: Waist, Hip, Leg Length
- Secondary: None
- Not needed: Chest, Shoulder Width, Arm Length

**Jackets/Coats**:
- Primary: Chest, Shoulder Width, Arm Length
- Secondary: Waist
- Not needed: Hip, Leg Length

**Formal Shirts**:
- Primary: Chest, Shoulder Width, Arm Length
- Secondary: Waist
- Not needed: Hip, Leg Length

**Shorts**:
- Primary: Waist, Hip
- Secondary: Leg Length (for inseam)
- Not needed: Chest, Shoulder Width, Arm Length

### Implementation
The recommendation engine should:
1. Filter user measurements based on selected clothing type
2. Only compare relevant measurements against size chart
3. Display only contextually relevant measurements in comparison tables
4. Adjust confidence scoring based on fewer but more relevant data points

## Accessibility
- WCAG AA contrast maintained with dark text on light backgrounds
- Focus states: 2px ring with offset
- Form labels always visible (no placeholder-only)
- Touch targets minimum 44x44px on mobile
- Keyboard navigation for all interactive elements
