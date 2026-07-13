# Campus Network Dashboard

A modern, beautiful network monitoring dashboard built with React, Vite, and Tailwind CSS.

🚀 **Live Demo**: Connect to your Firebase database and start monitoring!

## Features

✨ **Modern Design**
- Beautiful gradient UI with CampusNet design system
- Responsive layout (works on mobile, tablet, desktop)
- Dark mode by default with smooth transitions
- Intuitive navigation and user experience

🔐 **Authentication**
- Firebase authentication
- Session persistence with localStorage
- Secure logout functionality

📊 **Dashboard**
- Real-time device monitoring
- Device status indicators (Online/Offline)
- Network metrics (Latency, Signal Strength)
- Device details view
- Location tracking

🎫 **Ticket Management**
- Track open tickets
- View fixed tickets history
- Problem categorization
- Real-time updates
- Device assignment tracking

## Tech Stack

- **React 18** - UI library
- **Vite** - Fast build tool
- **Tailwind CSS** - Utility-first CSS
- **React Router 7** - Client-side routing
- **Firebase** - Realtime database & authentication
- **Lucide React** - Icons
- **Radix UI** - Accessible components

## Installation

1. Clone the repository
```bash
git clone https://github.com/migueljames095-gif/campus-network-dashboard.git
cd campus-network-dashboard
```

2. Install dependencies
```bash
npm install
```

3. Start development server
```bash
npm run dev
```

4. Open browser to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run deploy` - Build and deploy to Firebase
- `npm run serve` - Run Firebase emulator

## Project Structure

```
src/
├── app/
│   ├── components/          # React components
│   │   ├── Root.jsx
│   │   ├── LoginPage.jsx
│   │   ├── DashboardPage.jsx
│   │   ├── DeviceCard.jsx
│   │   ├── DeviceDetailsPage.jsx
│   │   ├── Sidebar.jsx
│   │   ├── TicketsSection.jsx
│   │   └── TicketCard.jsx
│   ├── contexts/
│   │   └── AuthContext.jsx  # Firebase auth provider
│   ├── routes.jsx           # Route definitions
│   └── App.jsx              # Main app component
├── styles/                  # Global styles
│   ├── index.css
│   ├── tailwind.css
│   ├── theme.css
│   └── fonts.css
└── main.jsx                 # Entry point
```

## Configuration

### Firebase Setup

Update Firebase config in `src/app/contexts/AuthContext.jsx`:

```javascript
const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  databaseURL: 'YOUR_DATABASE_URL'
}
```

## Usage

1. **Login**: Enter your Firebase credentials
2. **Dashboard**: View all registered devices
3. **Device Details**: Click any device to see detailed metrics
4. **Tickets**: Monitor open and fixed tickets
5. **Real-time Updates**: All data updates automatically

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- ⚡ Fast load times with Vite
- 📦 Optimized bundle size
- 🚀 Production-ready builds
- 🔄 Real-time Firebase sync

## License

MIT

## Support

For issues or questions, please create a GitHub issue.
