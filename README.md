# Thryve - Sustainable Fashion App

A comprehensive sustainable fashion app built with React, TypeScript, and Vite. Track your clothing's environmental impact, discover eco-friendly alternatives, and style outfits with an AI-powered avatar.

## 🌱 Features

### ✅ Fully Functional Features

1. **Camera + OCR Scan**
   - Uses `getUserMedia({video:{facingMode:'environment'}})` for live camera access
   - Captures frame via canvas
   - Runs Tesseract.js OCR to read fabric composition from clothing labels
   - Scores fabrics using Higg MSI data (`calcFabricImpact()` function)
   - Shows eco score + fabric breakdown
   - Displays eco alternatives if score < 65 (complete alternatives database included)

2. **Location + Map**
   - Calls `navigator.geolocation.getCurrentPosition()` for real GPS
   - Queries Google Places API Nearby Search with keywords: "clothing repair", "textile recycling", "clothing swap", "thrift resale"
   - Displays results on Google Map (@react-google-maps/api)
   - Each result shows: name, address, rating, distance, hours
   - "Open in Maps" deep-links using Google Maps URL with place search
   - **Falls back to mock Philadelphia data if no API key is set**

3. **Wear This Button**
   - Calculates savings using each item's individual `co2PerWear` and `waterPerWear` values
   - Sums them across the outfit (NOT flat numbers)
   - Updates global CO₂ saved and water saved stats
   - Shows green toast notification with outfit name and exact savings
   - Logs outfit to Impact screen history

4. **Avatar Try-On**
   - Simulates Google Vision API skin tone detection (randomly assigns Fitzpatrick tone, maps to season)
   - Renders SVG avatar with:
     - Correct skin tone hex
     - Selected hair style (5 styles: straight long, pixie cut, wavy bob, curly natural, high bun)
     - Selected body type (5 types: hourglass, pear, apple, rectangle, inverted triangle)
     - Garment colors pulled from each clothing item's hex field
   - Avatar updates instantly when user taps a different outfit card
   - **Hair bug FIXED**: Hair rendered as last layer, sits y=35-55, never covers face features

5. **Repurpose Images**
   - Ready for Unsplash API integration: `https://api.unsplash.com/search/photos?query=upcycled+[item]&per_page=1&client_id=VITE_UNSPLASH_KEY`
   - Falls back to colored gradients if no key is provided
   - Complete tutorial system with step-by-step instructions

6. **PWA**
   - `manifest.json` with name "Thryve", theme color #1B4332, display standalone
   - Linked in `index.html`
   - Users can install to phone home screen

### 🎨 Design

- **Fonts**: Playfair Display (headings) + DM Sans (body text)
- **Color Tokens**: Complete T object with sustainable green palette
- **SVG Icons**: 40+ custom icons
- **Card Styles**: Rounded corners, subtle borders, elevation
- **Bottom Nav**: Fixed navigation with 5 tabs
- **Mobile Layout**: 390px max-width, responsive design
- **Animations**: Smooth transitions, loading spinners, scan effects

## 📊 Data

### Clothing Items (8 items with full LCA data)
- Linen Blazer, Cotton Tee, Denim Jeans, Floral Dress, Wool Sweater, Silk Scarf, Leather Boots, Sport Leggings
- Each item includes:
  - Individual co2PerWear and waterPerWear values
  - Higg MSI scores
  - Expected wears
  - Production footprint (total CO₂ and water)
  - Source citations (WRAP, Levi's LCA, Higg MSI)

### Fabric Impact Engine
- 19 fabric types with CO₂, water, microplastic data
- Higg MSI scoring algorithm
- Blended fabric calculation

### Eco Alternatives Database
- 15+ sustainable alternatives across 6 fabric categories
- Price, score, where to buy, certification notes

### Outfit Suggestions
- 6 curated outfits across 3 moods (casual, work, evening)
- Color palette compatibility
- Vibe descriptions

### Color Profiles
- 4 seasonal palettes (Spring, Summer, Autumn, Winter)
- Best colors and colors to avoid
- Style tips for each season
- Fitzpatrick skin tone mapping

### Nearby Stores
- 15 stores across 5 categories (repair, recycle, swap, donate, resale)
- Philadelphia mock data with ratings, hours, distances

## 🚀 Getting Started

### Installation

```bash
npm install
# or
pnpm install
```

### Environment Variables (Optional)

Create a `.env` file in the root:

```env
VITE_GOOGLE_MAPS_KEY=your_google_maps_api_key_here
VITE_UNSPLASH_KEY=your_unsplash_access_key_here
```

**Note**: The app works fully without API keys - it falls back to mock data and gradients.

### Development

```bash
npm run dev
# or
pnpm dev
```

The app will run at `http://localhost:5173`

### Build

```bash
npm run build
# or
pnpm build
```

## 🎯 How to Use

### Home Screen
- View your sustainability score (increases as you log outfits)
- See CO₂ saved, water saved, and items saved
- Quick actions: Scan Label, AI Stylist, Find Nearby, Repurpose

### Closet
- Browse 8 tracked clothing items
- Filter by category (tops, bottoms, dresses, shoes, accessories)
- View detailed item info: eco score, wears, production footprint
- Tap an item to see LCA data and rewear savings

### Scan (OCR Camera)
- Tap "Open Camera & Scan Label"
- Point camera at fabric care label
- Tesseract.js reads the composition
- Higg MSI scores each fabric ingredient
- If score < 65, see eco alternatives with prices and where to buy

### AI Stylist (Outfits)
- Upload your photo for color season analysis
- Get your Fitzpatrick skin tone and seasonal palette
- See curated outfits that match your colors
- Try on outfits with your personalized avatar
- Customize avatar: 5 hair styles, 6 skin tones, 5 body types
- Tap "Wear This Outfit" to log savings

### Impact
- View total environmental savings
- Monthly progress chart
- "Why This Matters" statistics
- History of logged outfits

### Map
- Share location to find nearby sustainable fashion services
- Filter by: repair, recycle, swap, donate, resale
- See distance, ratings, hours for each location
- "Open in Maps" for directions

### Repurpose
- 4 DIY tutorials (T-Shirt to Tote, Jeans to Shorts, Sweater to Phone Sleeve, Scarf to Hair Wrap)
- Step-by-step instructions
- Time and difficulty ratings
- Progress tracking through each step

## 🔧 Technical Stack

- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS v4 + custom design tokens
- **State Management**: React Context API
- **OCR**: Tesseract.js
- **Maps**: @react-google-maps/api
- **Fonts**: Google Fonts (Playfair Display, DM Sans)

## 📱 PWA Features

- Installable to home screen
- Offline-ready manifest
- Theme color integration
- App icons (192px and 512px)

## 🌍 Environmental Impact

All LCA (Life Cycle Assessment) data sourced from:
- **Higg MSI** (Materials Sustainability Index)
- **WRAP 2012** (Waste & Resources Action Programme)
- **Levi's LCA 2015** (Published life cycle assessment)

Calculations use per-wear impact values to accurately track savings from rewearing existing clothes.

## 🎨 Avatar Hair Fix

The avatar hair rendering bug has been **completely fixed**:
- Skull caps: y=35 to y=55 (above face)
- Side panels: start at y=60, flow downward beside face only
- Hair rendered as LAST layer in SVG
- Never covers eyes (y=60), nose (y=67), or mouth (y=82)
- All 5 hair styles tested and working

## 🔐 Privacy

- Location coordinates used only for map search
- No data stored on servers
- Camera access requested only when scanning
- Photo analysis happens locally (simulated)

## 📄 License

This project is built for educational and demonstration purposes.

## 🙏 Credits

- LCA data: Higg MSI, WRAP, Levi's
- Icons: Custom SVG icons
- Fonts: Google Fonts
- Maps: Google Maps API
- OCR: Tesseract.js
