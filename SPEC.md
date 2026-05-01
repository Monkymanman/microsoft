# Human Benchmark Clone - Dashboard Specification

## Project Overview
- **Project Name**: Human Benchmark Clone
- **Type**: Single-page HTML website with multiple game sections
- **Core Functionality**: A dashboard showcasing 6 brain training games with a global leaderboard
- **Target Users**: Users looking to test and improve cognitive abilities

## UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo and nav links
- **Hero Section**: Welcome banner with quick stats
- **Games Grid**: 6 game cards in a 3x2 grid
- **Leaderboard Section**: Top performers table
- **Footer**: Copyright and links

### Responsive Breakpoints
- Desktop: 1200px+ (3 columns)
- Tablet: 768px-1199px (2 columns)
- Mobile: <768px (1 column)

### Visual Design

#### Color Palette
- **Background**: #0a0a0f (deep dark)
- **Card Background**: #12121a (dark card)
- **Primary Accent**: #00ff88 (neon green)
- **Secondary Accent**: #ff3366 (hot pink)
- **Tertiary Accent**: #00ccff (cyan)
- **Text Primary**: #ffffff
- **Text Secondary**: #8888aa
- **Border**: #2a2a3a

#### Typography
- **Font Family**: 'Outfit' (headings), 'JetBrains Mono' (numbers/stats)
- **Heading Sizes**: H1: 48px, H2: 32px, H3: 24px
- **Body**: 16px
- **Stats/Numbers**: 14px monospace

#### Visual Effects
- Card hover: translateY(-8px) with glow shadow
- Gradient borders on cards
- Subtle particle/grid background pattern
- Neon glow effects on interactive elements

### Components

#### Navigation Bar
- Logo (left): "HUMAN BENCHMARK" with gradient text
- Nav Links (right): Games, Leaderboard, About
- Active state: neon underline

#### Game Cards (6 total)
1. **Reaction Time** - Test your reaction speed
2. **Aim Trainer** - Click accuracy test
3. **Sequence Memory** - Remember the sequence
4. **Number Memory** - Remember digits
5. **Verbal Memory** - Word recall test
6. **Chimp Test** - Cognitive test for chimpanzees

Each card contains:
- Icon (emoji)
- Title
- Description
- Best Score display
- Play button

#### Leaderboard Table
- Rank column with medal icons (🥇🥈🥉)
- Username
- Total points
- Games played
- Average score

## Functionality Specification

### Core Features
1. **Navigation**: Smooth scroll to sections
2. **Game Cards**: Hover effects, clickable (placeholder)
3. **Leaderboard**: Static data display with 10 entries
4. **Stats Display**: Show personal best scores

### User Interactions
- Hover on cards: lift effect with glow
- Click on cards: alert showing game coming soon
- Smooth scroll navigation

### Data Handling
- Static leaderboard data (no backend)
- LocalStorage for personal best scores (optional)

## Acceptance Criteria
- [ ] Dashboard loads with all 6 game cards visible
- [ ] Leaderboard displays 10 users with scores
- [ ] Navigation works with smooth scroll
- [ ] Cards have hover animations
- [ ] Responsive on all screen sizes
- [ ] Dark theme with neon accents applied
- [ ] All fonts load correctly