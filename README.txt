OPEN SHELF — MULTI-PAGE DIGITAL LIBRARY WEBSITE
================================================

CONTENTS
- index.html: Home page
- pages/catalog.html: Searchable and filterable book catalogue
- pages/book.html: Individual book details
- pages/reader.html: Sample reading room
- pages/about.html: About and vision
- pages/contact.html: Contact form demo
- pages/login.html and pages/register.html: Demo account pages
- pages/dashboard.html: Saved books / personal shelf
- css/style.css: Responsive styling
- js/data.js: Sample book catalogue
- js/app.js: Navigation and interactive features

HOW TO RUN
1. Extract the ZIP file.
2. Open the extracted OpenShelf_Submission folder in VS Code.
3. Recommended: install the "Live Server" extension.
4. Right-click index.html and choose "Open with Live Server".
5. Navigate using the menu links.

You can also open index.html directly in a browser for a basic preview.
For Android, extract the ZIP and open the folder in SPCK Editor. Open index.html and use Preview.

INTERACTIVE FEATURES
- Responsive navigation menu
- Search books by title, author or category
- Filter books by category
- Sort by title or popularity
- Book detail pages and sample reader
- Save / unsave titles to My Shelf using browser localStorage
- Demo register and sign-in forms
- Contact form feedback

IMPORTANT SUBMISSION / PRODUCTION NOTES
This package is a functional front-end prototype. It does NOT yet include a live backend,
secure user authentication, a continuously synced database, a real payment gateway, or
a production contact-message service. Demo account and saved-book information are stored
in the current browser only. Do not enter real passwords.

For a production release:
- Connect Supabase using your own project URL and anon key.
- Configure Supabase Auth and database tables / Row Level Security.
- Add a verified payment provider integration. Never put secret payment keys in browser code.
- Add only book files and excerpts that you own, have permission to distribute, or that are
  legally in the public domain. The sample reader contains short previews, not full books.

CUSTOMISING THE CATALOGUE
Open js/data.js and add another object to BOOKS using this pattern:
{
 id: 13,
 title: "Book title",
 author: "Author name",
 category: "Literature",
 year: 2024,
 description: "A short description of the book.",
 color: "#526746",
 popular: 80,
 excerpt: "A short authorised preview."
}
Use a unique numeric id and one of the categories already listed, or add a new category
to the filter options in pages/catalog.html.

Open Shelf — Your next chapter starts here.
