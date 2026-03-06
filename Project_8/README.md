Laundry Services Landing Page

A simple _responsive Laundry Services landing page_ built using _HTML and CSS_.
This project demonstrates a clean UI with a _navigation bar, hero section, and mobile hamburger menu using pure CSS (no JavaScript)_

🚀 Features
1.Responsive Navigation Bar
2.Mobile Hamburger Menu (CSS `:checked` pseudo-class)
3.Hero Section with image and CTA button
4.Clean and simple layout
5.Mobile responsive design using _media queries_
6.CSS hover effects and transitions

🛠️ Technologies Used

1._HTML5_ 2._CSS3_
3.Flexbox
4.Media Queries
5.CSS Pseudo Classes (`:checked`)

Project Structure
laundry-services
│
├── index.html
├── style.css
├── image.png
└── README.md

Responsive Design

The website becomes mobile friendly using _CSS media queries_.

@media (min-width:316px) and (max-width:747px)

In mobile view:

1.Navigation links are hidden
2.Hamburger icon appears
3.Menu slides from the side
4.Hero section stacks vertically

Hamburger Menu (CSS Only)

The mobile menu works using the _checkbox hack_ and the `:checked` pseudo-class.

```
#menu-toggle:checked ~ .menu{
  right:0;
}


When the hamburger icon is clicked:
1. Checkbox becomes checked
2. CSS detects `:checked`
3. Menu slides into the screen

No JavaScript is required.


How to Use

Follow these steps to run the project:

1. *Download or Clone the Repository*
2.Open the Project Folder
  cd laundry-services
3.Run the Website
4.Open the index.html file in your browser.

Example:
double click index.html
or open with Live Server (VS Code).


```
