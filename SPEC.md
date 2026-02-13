# Virtual Pet Game Specification

## Project Overview
- **Project name**: Pixel Pal
- **Type**: Single-page HTML game
- **Core functionality**: A virtual pet care game where players feed, play with, and keep their pet healthy and happy
- **Target users**: Casual gamers of all ages

## UI/UX Specification

### Layout Structure
- **Container**: Centered card (max-width: 420px) with rounded corners
- **Sections**:
  1. Header with game title
  2. Pet display area (central focus)
  3. Stats panel (hunger, happiness, energy, health)
  4. Action buttons row
  5. Status message area

### Visual Design

#### Color Palette
- **Background**: `#1a1a2e` (deep navy)
- **Card background**: `#16213e` (dark blue)
- **Card border/accent**: `#e94560` (coral pink)
- **Primary text**: `#eaeaea` (off-white)
- **Secondary text**: `#a0a0a0` (gray)
- **Stat bars**:
  - Hunger: `#ff6b6b` (red)
  - Happiness: `#ffd93d` (yellow)
  - Energy: `#6bcb77` (green)
  - Health: `#4d96ff` (blue)
- **Button primary**: `#e94560` (coral pink)
- **Button hover**: `#ff6b81` (light coral)
- **Danger state**: `#ff4757` (bright red)

#### Typography
- **Font family**: "Press Start 2P" (Google Fonts) for headings, "Nunito" for body
- **Title**: 1.5rem, coral pink
- **Stats labels**: 0.7rem, uppercase
- **Status messages**: 0.8rem

#### Spacing
- Card padding: 2rem
- Section gaps: 1.5rem
- Button gaps: 0.75rem

#### Visual Effects
- Card: subtle box-shadow with coral glow
- Pet: CSS bounce animation (idle), shake animation (refuse), jump animation (happy)
- Stat bars: smooth width transitions (0.5s ease)
- Buttons: scale transform on hover (1.05)
- Status message: fade-in animation

### Components

#### Pet Display
- Large emoji-based pet (🐱 default, changes based on state)
- States: happy (😊), hungry (😫), sleepy (😴), sad (😢), sick (🤢), dead (💀)
- Size: 80px font-size

#### Stats Display
- 4 horizontal progress bars
- Each bar has label, value (0-100), and visual fill
- Bar height: 12px, border-radius: 6px

#### Action Buttons
- 4 buttons: Feed 🍖, Play 🎾, Sleep 💤, Heal 💊
- Pill-shaped with emoji icons
- Disabled state when action not available

#### Status Message
- Shows current pet state and event descriptions
- Auto-updates based on actions and time

## Functionality Specification

### Core Features
1. **Stats System**:
   - Hunger: decreases over time (faster), increases with feeding
   - Happiness: decreases over time, increases with play
   - Energy: decreases over time, restores with sleep
   - Health: decreases when other stats are low, recovers slowly

2. **Actions**:
   - Feed: +30 hunger, -5 energy, takes 2 seconds
   - Play: +25 happiness, -15 energy, takes 3 seconds
   - Sleep: +40 energy, -10 hunger (sleeping cannot do other actions)
   - Heal: +20 health (only available when health < 50)

3. **Time-based Events**:
   - Stats decrease every 2 seconds
   - Pet mood changes based on lowest stat
   - Random events (pet refuses food occasionally)

4. **Game Over**:
   - Triggers when health reaches 0
   - Shows "Game Over" with restart button
   - All stats freeze

### User Interactions
- Click buttons to perform actions
- Visual feedback for each action
- Pet animation responds to actions
- Status message updates

### Edge Cases
- Buttons disabled during action animation
- Cannot feed while sleeping
- Cannot play if energy < 10
- Stats capped at 0-100

## Acceptance Criteria
1. ✅ Game loads with pet visible and all stats at 100%
2. ✅ Stats visibly decrease over time
3. ✅ Each button click affects appropriate stats
4. ✅ Pet emoji changes based on state
5. ✅ Pet performs animations on actions
6. ✅ Game over triggers at 0 health
7. ✅ Restart button resets all values
8. ✅ All visual styling matches spec (colors, fonts, spacing)
