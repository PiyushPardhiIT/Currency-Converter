# Currency Converter

A modern, responsive currency converter application built with React and Vite. Convert between multiple currencies in real-time using live exchange rates.

## Features

- 🌍 Real-time currency conversion with live exchange rates
- 💱 Support for 150+ currencies worldwide
- 🔄 Swap currencies with a single click
- 📱 Fully responsive design with Tailwind CSS
- ⚡ Fast and lightweight powered by Vite
- 🎨 Clean and intuitive user interface

## Demo

![Currency Converter](https://images.pexels.com/photos/3532540/pexels-photo-3532540.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=2)

## Tech Stack

- **Frontend Framework:** React 18+
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **API:** ExchangeRate-API (https://exchangerate-api.com/)
- **Package Manager:** npm

## Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Setup

1. Clone the repository:

```bash
git clone https://github.com/yourusername/currency-converter.git
cd currency-converter
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open your browser and navigate to:

```
http://localhost:5173
```

## Project Structure

```
src/
├── components/
│   ├── InputBox.jsx          # Currency input component
│   └── index.js              # Component exports
├── hooks/
│   └── useCurrencyInfo.js   # Custom hook for fetching exchange rates
├── App.jsx                   # Main application component
├── App.css                   # App styles
├── main.jsx                  # Application entry point
└── index.css                 # Global styles
```

## How It Works

1. **Fetch Exchange Rates:** The `useCurrencyInfo` hook fetches live exchange rates from ExchangeRate-API for the selected "From" currency
2. **Display Currencies:** All available currencies are displayed in dropdown menus
3. **Convert Amount:** Enter the amount you want to convert and click "Convert"
4. **Swap Currencies:** Click the "Swap" button to quickly reverse the currency pair
5. **Real-time Updates:** Exchange rates update automatically when you change the "From" currency

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## API Integration

This application uses **ExchangeRate-API** for real-time currency data:

- Free tier: Up to 1,500 requests per month
- No authentication required
- Supports 150+ currencies
- Accurate and reliable exchange rates

**API Endpoint:** `https://api.exchangerate-api.com/v4/latest/{currency}`

## Features & Usage

### Convert Currency

1. Select the currency to convert from (left side)
2. Enter the amount
3. Select the target currency (right side)
4. Click "Convert" to see the result

### Swap Currencies

Click the "Swap" button to instantly swap the source and target currencies and their values

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Author

Created as a React learning project.

## Acknowledgments

- Background image from [Pexels](https://www.pexels.com)
- Exchange rates from [ExchangeRate-API](https://exchangerate-api.com)
- UI components styled with [Tailwind CSS](https://tailwindcss.com)
- Built with [Vite](https://vitejs.dev) and [React](https://react.dev)
