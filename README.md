# Point of Sale Application

This is a Point of Sale (POS) application designed to manage sales transactions, inventory, and customer data efficiently. The application provides a user-friendly interface for both customers and administrators.

## Features

- **User Authentication**: Secure login for users to access the system.
- **Dashboard**: Overview of sales, inventory, and customer statistics.
- **Product Management**: Add, edit, and delete products in the inventory.
- **Shopping Cart**: Users can add products to their cart and proceed to checkout.
- **Checkout Process**: Streamlined process for completing sales transactions.
- **Order Management**: View and manage past orders.
- **Customer Management**: Keep track of customer information and purchase history.
- **Reports**: Generate sales and inventory reports for analysis.
- **Settings**: Configure application settings and preferences.

## Project Structure

- **src**: Contains all the source code for the application.
  - **app**: Main application files including routing and providers.
  - **pages**: Individual pages for different functionalities.
  - **components**: Reusable components for the UI.
  - **hooks**: Custom hooks for managing state and side effects.
  - **services**: API services for handling data requests.
  - **store**: State management setup.
  - **styles**: Global styles for the application.
  - **types**: TypeScript types for better type safety.
- **index.html**: Main HTML file for the application.
- **README.md**: Documentation for the project.
- **package.json**: Project dependencies and scripts.
- **tsconfig.json**: TypeScript configuration.
- **vite.config.ts**: Configuration for Vite build tool.

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```
   cd pos-app
   ```
3. Install dependencies:
   ```
   npm install
   ```

## Usage

To start the development server, run:
```
npm run dev
```

Open your browser and navigate to `http://localhost:3000` to view the application.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.