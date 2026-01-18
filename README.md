# E-Commerce React Application

A modern, fully-functional e-commerce application built with React and Redux, featuring user authentication, product browsing, shopping cart functionality, and a checkout system.

## 🚀 Features

- **User Authentication**: Secure login system using JWT tokens with DummyJSON API
- **Product Display**: Browse and search through a wide range of products
- **Category Filtering**: Filter products by categories
- **Pagination**: Navigate through products with smooth pagination
- **Shopping Cart**: Add, remove, and manage products in your cart
- **Cart Badge**: Real-time cart item count displayed in the navigation bar
- **Checkout Page**: Review cart items and see total price calculation
- **Persistent Storage**: Cart data persists in localStorage
- **Responsive Design**: Mobile-friendly UI that works on all devices
- **Modern UI/UX**: Clean, gradient-based design with smooth animations

## 🛠️ Technologies Used

- **React** (v18.3.1) - Frontend library
- **Redux Toolkit** - State management
- **React Redux** - React bindings for Redux
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client for API calls
- **CSS3** - Custom styling with gradients and animations

## 📋 Prerequisites

Before running this application, make sure you have:

- Node.js (v14 or higher)
- npm or yarn package manager

## 🔧 Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd ecommerce-app
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## 📱 Usage

### Login
Use the following demo credentials to log in:
- **Username**: emilys
- **Password**: emilyspass

### Browse Products
- View all products on the home page
- Use the search bar to find specific products
- Filter products by category
- Navigate through pages using pagination

### Shopping Cart
- Click "Add to Cart" on any product
- View cart count in the navigation bar
- Go to checkout to review items
- Adjust quantities or remove items
- See total price including tax

## 🏗️ Project Structure

```
ecommerce-app/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   ├── Navbar.css
│   │   ├── ProductCard.js
│   │   ├── ProductCard.css
│   │   ├── Pagination.js
│   │   ├── Pagination.css
│   │   └── PrivateRoute.js
│   ├── pages/
│   │   ├── Login.js
│   │   ├── Login.css
│   │   ├── Home.js
│   │   ├── Home.css
│   │   ├── Checkout.js
│   │   └── Checkout.css
│   ├── store/
│   │   ├── store.js
│   │   └── slices/
│   │       ├── authSlice.js
│   │       ├── productSlice.js
│   │       └── cartSlice.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## 🔑 Key Implementation Details

### State Management
- **Redux Toolkit** for efficient state management
- Three main slices: auth, products, and cart
- Async thunks for API calls
- Local storage integration for cart persistence

### Authentication
- JWT token-based authentication
- Token stored in localStorage
- Protected routes using PrivateRoute component
- Automatic redirect after successful login

### API Integration
- DummyJSON API for authentication: `https://dummyjson.com/auth`
- DummyJSON API for products: `https://dummyjson.com/products`
- Error handling with user-friendly messages

### Cart Functionality
- Add products to cart with quantity management
- Real-time cart total calculation
- Persistent storage using localStorage
- Cart badge showing item count in navbar

## 🎨 Design Features

- Gradient color scheme (Purple to Blue)
- Smooth hover effects and transitions
- Card-based product layout
- Responsive grid system
- Loading states and error handling
- Professional typography

## 🧪 Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (one-way operation)

## 📦 Dependencies

```json
{
  "react": "^18.3.1",
  "react-dom": "^18.3.1",
  "react-redux": "^9.2.0",
  "@reduxjs/toolkit": "^2.5.0",
  "react-router-dom": "^7.1.4",
  "axios": "^1.7.9"
}
```

## 🔐 Security Considerations

- JWT tokens stored securely in localStorage
- Private routes protected with authentication checks
- Error messages don't expose sensitive information
- HTTPS recommended for production deployment

## 🚀 Deployment

To build for production:

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 🐛 Known Issues & Future Enhancements

### Future Enhancements:
- User registration functionality
- Product details page
- Wishlist feature
- Order history
- Payment gateway integration
- User profile management
- Product reviews and ratings
- Advanced search and filters
- Image gallery for products

## 👨‍💻 Developer Notes

### Implementation Choices:

1. **Redux Toolkit**: Chosen for its simplified Redux setup and built-in best practices
2. **Functional Components**: Used throughout for modern React patterns and hooks
3. **CSS Modules**: Separate CSS files for better organization and maintainability
4. **localStorage**: Used for cart persistence to enhance user experience
5. **React Router**: For clean, declarative routing

### Challenges Faced:

1. **State Synchronization**: Ensuring cart state syncs between Redux store and localStorage
2. **Pagination Logic**: Implementing efficient pagination with category filtering
3. **Authentication Flow**: Managing JWT tokens and protected routes
4. **Responsive Design**: Creating a layout that works across all device sizes

### Improvements Made:

1. Added search functionality for better product discovery
2. Implemented discount badges on products
3. Added loading states for better UX
4. Created detailed error messages
5. Added tax calculation in checkout
6. Implemented quantity controls in cart

## 📄 License

This project is created for educational purposes as part of a technical interview task.

## 🤝 Contributing

This is an interview task project. However, feedback and suggestions are welcome!

## 📧 Contact

For any questions or clarifications about this project, please reach out during the interview process.

---

**Built with ❤️ using React and Redux**
