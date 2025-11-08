# Metal Investment Workspace

Welcome to the Metal Investment Workspace! This project is designed to provide a user-friendly web application for investing and saving in a variety of rare, precious, and industrial metals. Our platform goes beyond traditional investments by offering a diverse range of metals, including Indium, Scandium, Rhenium, Osmium, Iridium, Ruthenium, Copper, Bronze, and more.

## Features

- **Clean, Modern UI**: A visually appealing interface with a glass-finish background and an olive green theme, complemented by pastel colors.
- **Customer-Centric UX**: Simple navigation, easy onboarding, and instant KYC processes.
- **Metal Marketplace**: Real-time price listings and daily price charts for each supported metal.
- **CRUD Admin**: Full management capabilities for metal products, including price and stock control.
- **Buy/Sell Operations**: Safe and instant transactions with digital confirmations.
- **Portfolio Tracking**: Monitor owned metals, daily value, and total returns.
- **Price Alerts**: Notifications for price changes based on user preferences.
- **Monthly Reports**: Downloadable reports for purchases, sales, and price movements.
- **QR Code Payments**: Quick payment options using QR codes for transactions.
- **Security**: Bank-grade security measures and best practices for transaction safety.
- **Auto-Invest**: SIP feature for periodic investments.
- **User Support**: 24/7 chat and support system.

## Project Structure

The project is organized into the following main directories:

- **client**: Contains the React application for the front-end.
- **server**: Contains the Express application for the back-end.
- **infra**: Contains infrastructure-related files, including Docker configurations.
- **scripts**: Contains scripts for database seeding and migration.
- **.vscode**: Contains settings for the development environment.
- **root files**: Includes workspace configuration, package.json, README.md, and LICENSE.

## Getting Started

To get started with the project, follow these steps:

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd metal-investment-workspace
   ```

2. **Install dependencies**:
   - For the client:
     ```
     cd client
     npm install
     ```
   - For the server:
     ```
     cd server
     npm install
     ```

3. **Set up environment variables**:
   - Copy the `.env.example` file in the `infra` directory to `.env` and configure your environment variables.

4. **Run the application**:
   - Start the server:
     ```
     cd server
     npm start
     ```
   - Start the client:
     ```
     cd client
     npm start
     ```

5. **Access the application**:
   Open your browser and navigate to `http://localhost:3000` to view the application.

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue for any suggestions or improvements.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.