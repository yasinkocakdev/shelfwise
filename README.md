<img src="docs/cover.png" alt="Shelfwise: nine different book spines that spell the name, on a shelf with a brass plate" width="100%">

# Shelfwise

**Your library, always in order.** A responsive website for a small community library: browse the books, look at one book, explore the categories and fill in a borrowing form. Built with HTML5, CSS and Bootstrap 5.

**Live site:** https://shelfwise.yasinkocakdev.workers.dev

![Shelfwise home page on desktop](docs/screenshots/home-desktop.png)

**Status:** the static site is finished. The next stage moves it to ASP.NET Core MVC with a real database. The library, its address and its members are fictional.

## Pages

| Page | File | What is on it |
|---|---|---|
| Home | `index.html` | Introduction, features, four featured books |
| Books | `books.html` | Category shortcuts and 12 book cards with their status |
| Book detail | `book-detail.html` | Cover, details table, accordion, similar books |
| Categories | `categories.html` | Six category cards and a table of all books |
| Borrow | `borrow.html` | Borrowing form and the rules |
| About | `about.html` | Story, opening hours, common questions |
| Contact | `contact.html` | Contact form and details |
| Not found | `404.html` | Shown for unknown addresses |

<p>
  <img src="docs/screenshots/home-phone.png" width="260" alt="Home page on a phone">
  <img src="docs/screenshots/books-phone.png" width="260" alt="Book list on a phone">
  <img src="docs/screenshots/borrow-phone.png" width="260" alt="Borrowing form on a phone">
</p>

## Good to know

- Works on phones, tablets and desktops.
- No internet connection is needed: Bootstrap 5.3, Bootstrap Icons and all pictures are local files.
- There is no JavaScript of its own, only Bootstrap's bundle for the menu and the accordions.
- The covers and illustrations were drawn as SVG for this project. All 12 books are out-of-copyright classics.

## Limits

- One sample detail page (*Frankenstein*): every "Details" link opens it.
- The forms check the answers in the browser but send nothing.

## How to run

Open `web/index.html` in a browser. There is nothing to install.

## Next: ASP.NET Core MVC

1. Shared layout and one view for each page.
2. `Book` and `Category` models with EF Core, so the pages read from a database.
3. A real detail page for every book.
4. Working forms with server-side validation.

The static site was built with the help of Claude Code. I plan to write the MVC version myself, to learn how it works.

## License

Bootstrap and Bootstrap Icons are MIT licensed.
