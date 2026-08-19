# Fresh & Direct

A simple grocery shopping website built with **HTML, CSS, and vanilla JavaScript**.

This project was created mainly to practise implementing **shopping cart logic with JavaScript**, including quantities, adding products to a cart, and storing cart data in the browser.

## Features

- Display grocery products
- Increase and decrease product quantities
- Add products to the shopping cart
- Prevent adding a product when its selected quantity is 0
- Increase the quantity when the same product is added again
- Store cart data using `localStorage`
- Cart page for viewing/managing cart items
- Simple responsive styling with CSS

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Browser `localStorage`

## Project Structure

```text
Fresh-and-Direct/
│
├── home.html
├── cart.html
│
├── home.css
├── cart.css
│
├── images/
│   └── product images
│
├── .gitignore
└── README.md
```

## How to Run

No installation or build tools are required.

1. Clone or download the repository.
2. Open `home.html` in a web browser.
3. Select product quantities and add products to the cart.
4. Open the Cart page to view the stored cart items.

## Main Practice Goal

The main purpose of this project was to understand how a shopping cart can be implemented using JavaScript.

The project uses `localStorage` to save cart data so that the cart can be accessed from the Cart page without using a backend or database.

## Future Improvements

Possible improvements for future practice:

- Add product search and filtering
- Add product categories
- Add a checkout page
- Add an About Us page
- Improve responsive design
- Add product removal and cart quantity controls
- Add a total price calculation
- Add a backend/database
