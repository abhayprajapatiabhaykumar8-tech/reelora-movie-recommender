# Reelora - Movie Recommendation Website

A responsive movie recommendation website built with HTML, CSS and JavaScript.
Search any actor or movie (Bollywood, Hollywood, Telugu, Tamil and more), watch on YouTube in one click, and get similar movie suggestions.

**Live demo:** https://YOUR-GITHUB-USERNAME.github.io/reelora-movie-recommender/

## Features
- Live search while you type (movie, genre or actor)
- Full filmography of any actor using the TMDB API
- Language filter: Bollywood (Hindi), Hollywood (English), Telugu, Tamil
- Recommendation engine: content-based filtering on shared genres, plus TMDB recommendations
- Live new-release banner with trailer links (rotates every 5 seconds)
- Real movie posters with a designed fallback poster
- Responsive layout for mobile, tablet and laptop

## Tech used
HTML5, CSS3, JavaScript (no framework), TMDB REST API

## How the recommendation works
1. Every movie has genre tags such as comedy or drama.
2. Other movies get 1 point for each tag shared with the chosen movie.
3. The movies with the most points are shown as "More like this".

## Run on your computer
1. Download or clone this repository.
2. Open the folder in VS Code.
3. Install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## Turn on the movie database (free)
1. Create a free account at https://www.themoviedb.org and copy your API key (Settings > API).
2. In `index.html`, find `var TMDB_KEY = "";` and paste your key between the quotes.

Note: a key placed in front-end code is visible to visitors. Use a free personal key, and do not reuse it anywhere important.

## Real posters (optional)
Put poster images in the `posters` folder, named like `inception.jpg` or `3-idiots.jpg`. See `posters/ABOUT.txt`.

## Credits
This product uses the TMDB API but is not endorsed or certified by TMDB.
Built by YOUR NAME.

## License
MIT
