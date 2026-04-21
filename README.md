# FoodFacts App — Part 2

## Getting Started

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## Features
- Multi-page navigation with React Router v6
- Search nutrition info via Open Food Facts API
- Nutrition Detail page with full nutriment table
- Save/remove products with useReducer
- Saved Items page with count badge in NavBar
- Custom hook `useFoodSearch` with Axios
- Form validation in SearchBar
- Loading states, error handling, empty states
- useEffect cleanup to prevent state updates on unmounted components

## Project Structure

```
src/
├── components/
│   ├── SearchBar.jsx       # Controlled form with validation
│   ├── FoodCard.jsx        # Clickable card → navigates to detail
│   ├── FoodList.jsx        # Renders list of FoodCards
│   ├── NavBar.jsx          # NavLink navigation + saved count badge
│   └── ErrorMessage.jsx    # API error display
├── pages/
│   ├── HomePage.jsx        # Search experience
│   ├── DetailPage.jsx      # Full product info (useParams + useEffect)
│   └── SavedPage.jsx       # Saved products list
├── hooks/
│   └── useFoodSearch.js    # Custom hook: Axios + error handling
├── App.jsx                 # Router shell + useReducer for saved state
├── main.jsx                # BrowserRouter wrapper
└── index.css               # All styles
```

## Key Concepts Covered
- React Router v6 (`Routes`, `Route`, `NavLink`, `useNavigate`, `useParams`)
- Axios vs Fetch API
- Custom hooks
- `useReducer` for multi-action state
- Component lifecycle & `useEffect` cleanup
- Lifting state up
- Controlled forms with validation
