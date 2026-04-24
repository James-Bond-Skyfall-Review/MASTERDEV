# MasaTrade (Financial Edition)

Professional algorithmic position sizing system based on the Masaniello progression, optimized for trading and investment strategies.

![MasaTrade Dashboard](https://images.unsplash.com/photo-1611974714851-eb6051616803?q=80&w=2070&auto=format&fit=crop)

## Features

- **Trading Algorithm**: Advanced Masaniello-based position sizing to manage risk and targets.
- **Financial UI**: Clean, high-contrast interface designed for professional environments.
- **Equity Curve Visualization**: Real-time tracking of portfolio progression and net ROI.
- **Risk Management**: Dynamic recalculation of trade sizes based on successful capture rate.
- **Trade Logging**: Detailed execution logs with mobile-optimized views.

## How to Use for Trading

1. **Strategy Specs**: Define your starting capital and your average profit target (multiplier).
2. **Execution Plan**: Set the number of trades in your series and how many you expect to close in profit.
3. **Dynamic Sizing**: The app provides the exact position size (stake) for each trade.
4. **Track ROI**: See your portfolio growth and equity curve update in real-time as you record results.

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/masamaster-light.git
   cd masamaster-light
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## How to Use

1. **Initial Setup**: Enter your initial capital, event odds (fixed), total events, and expected wins.
2. **Progression**: The app will calculate your first stake.
3. **Record Results**: Use the "WIN" or "LOSS" buttons after each event.
4. **Follow the Algorithm**: The system recalculates the next stake automatically to ensure you reach your goal if your expected win count is met.
5. **Reset**: Use the Reset button in the navigation bar to start a new session.

## Technologies Used

- **Framework**: [React 19](https://react.dev/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Animations**: [Motion](https://motion.dev/)
- **Charts**: [Recharts](https://recharts.org/)
- **Build Tool**: [Vite 6](https://vitejs.dev/)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
