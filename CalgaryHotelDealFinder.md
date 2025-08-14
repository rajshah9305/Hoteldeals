# Calgary Hotel Deal Finder

A modern React application to help users find the best hotel deals in Calgary, Alberta. The app features an intuitive interface for searching and comparing budget-friendly accommodations with detailed information about amenities, pricing, and booking options.

## Features

- **Smart Search & Filtering**: Filter hotels by location, price range, amenities, and guest count
- **Real-time Results**: Dynamic search results with sorting options (price, rating, weekly rates)
- **Weekly Stay Discounts**: Special pricing for extended stays (7+ nights)
- **Comprehensive Hotel Information**: Detailed listings with amenities, features, and contact information
- **Direct Booking Links**: Quick access to major booking platforms (Booking.com, Expedia, Hostelworld)
- **Money-Saving Tips**: Built-in recommendations for budget-conscious travelers
- **Responsive Design**: Optimized for both desktop and mobile devices

## Hotel Categories

- **Ultra Budget**: Hostels and shared accommodations ($38-50/night)
- **Budget**: Basic hotels with essential amenities ($51-70/night)
- **Mid-Range Budget**: Hotels with additional amenities ($71-100/night)
- **Extended Stay**: Suites with kitchens, perfect for longer stays

## Technology Stack

- **Frontend**: React 18 with Hooks
- **Styling**: Tailwind CSS with custom components
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Package Manager**: pnpm

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/calgary-hotel-finder.git
cd calgary-hotel-finder
```

2. Install dependencies:
```bash
pnpm install
```

3. Start the development server:
```bash
pnpm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
pnpm run build
```

The built files will be in the `dist` directory.

## Deployment

This project is configured for easy deployment on Vercel:

1. Push your code to GitHub
2. Connect your GitHub repository to Vercel
3. Vercel will automatically detect the React app and deploy it

### Manual Deployment

```bash
pnpm run build
# Upload the dist folder to your hosting provider
```

## Project Structure

```
calgary-hotel-finder/
├── public/                 # Static assets
├── src/
│   ├── assets/            # Images and static files
│   ├── components/        # Reusable React components
│   │   └── ui/           # UI components (shadcn/ui)
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utility functions
│   ├── App.jsx           # Main application component
│   ├── App.css           # Application styles
│   ├── index.css         # Global styles
│   └── main.jsx          # Application entry point
├── index.html            # HTML template
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
└── README.md            # Project documentation
```

## Available Scripts

- `pnpm run dev` - Start development server
- `pnpm run build` - Build for production
- `pnpm run preview` - Preview production build locally
- `pnpm run lint` - Run ESLint

## Features in Detail

### Search Functionality
- Date range selection with automatic weekly stay detection
- Guest count selection (1-6 guests)
- Location filtering by Calgary areas (Downtown, Airport, Southwest, etc.)
- Price range slider ($30-200 CAD per night)

### Hotel Information
Each hotel listing includes:
- Pricing (nightly and weekly rates)
- Star ratings and guest reviews
- Complete address and phone number
- Amenity icons (WiFi, parking, breakfast, etc.)
- Key features and highlights
- Direct booking links to major platforms

### Responsive Design
- Mobile-first approach
- Optimized layouts for tablets and desktops
- Touch-friendly interface elements
- Fast loading and smooth interactions

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Hotel data compiled from various booking platforms
- Icons provided by Lucide React
- UI components inspired by shadcn/ui
- Built with React and Tailwind CSS

## Contact

For questions or suggestions, please open an issue on GitHub.

---

**Note**: This application displays sample hotel data for demonstration purposes. For actual bookings, please use the provided booking platform links.

