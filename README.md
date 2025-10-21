# Movie Recommendation App

A fully responsive web app for discovering and watching Bollywood, Tollywood, and Hollywood movies by genre or title—directly embedded from YouTube!

---

## Features

- **Genre-based Browsing:** Instantly filter movies by genre (Drama, Action, Comedy, Romance, Thriller, etc.).
- **Search Bar:** Instantly search all available movies by name, genre, or cinema type.
- **Responsive UI:** Works seamlessly across desktop, tablet, and mobile devices.
- **One-click YouTube Player:** Watch movies in an integrated modal player without leaving the page.
- **Intuitive Icons:** Enjoy a visually appealing, icon-rich movie grid.
- **Back & Close Buttons:** Easily exit the video and return to browsing.

---

## Technologies Used

- **HTML5**
- **Tailwind CSS** (via CDN)
- **JavaScript**
- **Font Awesome Icons** (via CDN)
- **YouTube Embed API**

---

## How to Use

1. **Browse by Genre:** Use the dropdown to filter movies by your favorite genre.
2. **Search:** Type any part of a movie name, genre, or cinema (Bollywood, Tollywood, Hollywood) to find movies instantly.
3. **Watch:** Click “Watch” to play the selected movie directly on the page.
4. **Exit Player:** Use the "Back" or "Close" buttons to return to the movie grid.

---

## How to Add Movies

- Open `index.html` and locate the `movies` array.
- Insert new movies as objects with the following properties:

{
genre: "YourGenre",
cinema: "Bollywood | Tollywood | Hollywood",
title: "Movie Title",
icon: "fa-icon-name",
yt: "https://www.youtube.com/watch?v=XXXXXXXXXXX"
}

text

- **`genre`**: Genre name (should match those in the genre dropdown)
- **`cinema`**: Which cinema the film belongs to
- **`title`**: Movie name
- **`icon`**: Font Awesome icon name (see [Font Awesome library](https://fontawesome.com/icons))
- **`yt`**: Full YouTube link (use official trailers/movies that are publicly available)

---

## Setup

1. **Clone or Download** this repository.
2. **Add your movie data** in the `movies` array inside `index.html`.
3. Open `index.html` in any modern web browser.
4. No build step or backend needed!

---

## Customization

- **Genres & Icons:** Expand the genres list with new categories and icons.
- **Styling:** Modify Tailwind classes or add your own styles in the `<style>` tag.
- **Movie Data:** Add as many movies as you want; just update the JS array.
- **Links:** Ensure YouTube URLs are valid; only public videos will play.

---

## License

MIT License

---

## Credits

- **Font Awesome** for beautiful movie icons
- **Tailwind CSS** for rapid, responsive styling
- **YouTube Embed API** for seamless video integration

---
