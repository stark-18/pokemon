# Pokémon Comparison and Battle Simulator

A web application built with React and Vite that allows users to compare two Pokémon, view their stats, and simulate a simple battle between them. The app fetches real Pokémon data from the [PokeAPI](https://pokeapi.co/), displays a gallery of Pokémon, and provides search suggestions for quick selection.

## Features

- **Pokémon Gallery:** Browse a rotating selection of Pokémon with images.
- **Search & Suggestions:** Quickly find Pokémon by name with live suggestions.
- **Comparison:** Compare two Pokémon side-by-side, including stats, abilities, height, and weight.
- **Battle Simulation:** Simulate a simple turn-based battle between the selected Pokémon.
- **Responsive Design:** Clean, modern UI styled with Tailwind CSS.

## Demo

![App Screenshot](public/pokeball.png)  
*Replace with an actual screenshot of your app UI.*

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or newer recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/your-username/pokemon-comparison-and-battle-simulator.git
   cd pokemon-comparison-and-battle-simulator
2. **Install dependencies:**
   npm install
   # or
   yarn install
3. **Start the development server:**
   npm run dev
   # or
   yarn dev
4. **Open http://localhost:5173 in your browser.**

### Build for Production
npm run build
# or
yarn build

### Preview Production Build
npm run preview
# or
yarn preview

### Project Structure
.
├── public/                # Static assets (images, icons)
├── src/
│   ├── [App.jsx](http://_vscodecontentref_/0)            # Main React component
│   ├── [main.jsx](http://_vscodecontentref_/1)           # Entry point
│   ├── [index.css](http://_vscodecontentref_/2)          # Tailwind CSS imports
│   └── assets/            # Additional assets
├── [index.html](http://_vscodecontentref_/3)             # HTML template
├── [tailwind.config.js](http://_vscodecontentref_/4)     # Tailwind CSS config
├── [postcss.config.js](http://_vscodecontentref_/5)      # PostCSS config
├── [package.json](http://_vscodecontentref_/6)           # Project metadata and scripts
└── [README.md](http://_vscodecontentref_/7)              # Project documentation

### Technologies Used
1. React
2. Vite
3. Tailwind CSS
4. PokeAPI


### Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

### License
MIT
Add a LICENSE file if you haven't already.

### Acknowledgements
PokeAPI for Pokémon data and images.
Vite for fast development tooling.
Tailwind CSS for utility-first styling.
Made with ❤️ by stark-18
   
