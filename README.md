# Movie Review Website

A modern, responsive movie review website built with React, Vite, and TailwindCSS.

## Features

- **Browse Movies**: View a collection of movies with filtering and sorting options
- **Movie Details**: Detailed information about each movie including cast, director, and synopsis
- **Reviews**: Read and write movie reviews with star ratings
- **Search**: Search movies by title, director, or actors
- **Responsive Design**: Mobile-friendly interface that works on all devices
- **Modern UI**: Clean, professional design with smooth animations and transitions

## Tech Stack

- **Frontend**: React 18 with functional components and hooks
- **Build Tool**: Vite for fast development and building
- **Styling**: TailwindCSS for utility-first CSS
- **Routing**: React Router for single-page application navigation
- **Icons**: Lucide React for beautiful, consistent icons
- **State Management**: React useState and useContext hooks

## Project Structure

```
movie-review-website/
├── public/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   ├── MovieCard.jsx
│   │   ├── ReviewCard.jsx
│   │   ├── SearchBar.jsx
│   │   └── RatingStars.jsx
│   ├── pages/               # Page components
│   │   ├── Home.jsx
│   │   ├── Movies.jsx
│   │   ├── MovieDetail.jsx
│   │   └── AddReview.jsx
│   ├── data/                # Mock data
│   │   └── movies.js
│   ├── styles/              # CSS files
│   │   └── globals.css
│   ├── App.jsx              # Main App component
│   └── main.jsx             # Entry point
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository or download the project files
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

### Development

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Building for Production

Build the application for production:

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

Preview the production build:

```bash
npm run preview
```

## Features Overview

### Home Page
- Hero section with call-to-action buttons
- Featured movies showcase
- Latest movies section
- Top-rated movies section
- Quick search functionality

### Movies Page
- Grid and list view modes
- Search by title, director, or actors
- Filter by genre
- Sort by title, year, rating, or number of reviews
- Responsive movie cards with hover effects

### Movie Detail Page
- Movie poster and基本信息
- Cast and crew information
- Synopsis/plot summary
- User reviews with star ratings
- Option to write a review

### Add Review Page
- Movie selection dropdown
- Star rating system
- Review text area with character count
- Form validation
- Success feedback

## Design Features

- **Responsive Design**: Mobile-first approach with breakpoints for tablets and desktops
- **Modern UI**: Clean, minimalist design with thoughtful spacing and typography
- **Accessibility**: Semantic HTML5 elements with proper ARIA labels
- **Performance**: Optimized images and efficient React rendering
- **User Experience**: Smooth transitions, hover effects, and loading states

## Customization

### Adding New Movies
Edit `src/data/movies.js` to add or modify movie data:

```javascript
{
  id: 7,
  title: "New Movie",
  year: 2024,
  genre: ["Action", "Drama"],
  director: "Director Name",
  actors: ["Actor 1", "Actor 2"],
  description: "Movie description...",
  poster: "image-url",
  rating: 4.5,
  reviews: [...]
}
```

### Styling
- Modify `tailwind.config.js` for custom theme colors
- Update `src/styles/globals.css` for global styles and utility classes
- Components use TailwindCSS classes for consistent styling

### Adding New Pages
1. Create a new component in `src/pages/`
2. Add the route in `src/App.jsx`
3. Update navigation in `src/components/Header.jsx`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Future Enhancements

- User authentication and profiles
- Backend API integration
- Movie trailers integration
- Advanced filtering options
- Social sharing features
- Comment replies and likes
- Movie recommendations
- Watchlist functionality
