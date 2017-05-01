# Styleguide Basics
blinden (wat moet er allemaal voorgelezen worden (bepalen aan de hand van tag/class/id))
tab scroll
form wel of geen label/placeholder
waar mag h1 gebruikt worden etc.
responsive
plaatjes een hover titel of niet?
aria/rules

## Accessible site for people with disabilities
To make the site accessible for people with disabilities there is a lot that can be done. On <a href="https://www.w3.org/TR/WCAG20/">Web Content Accessibility Guidelines (WCAG) 2.0</a> there are a lot of guidelines to help make the site more accessible for people with a lot of different disabilities, such as audio and visual disabilities.

One way to make the site more accessible is to make the content of the site [operable through a keyboard interface](https://www.w3.org/TR/WCAG20/#keyboard-operation). For example, a form could be accessible by pressing the tab button. When clicking the tab the focus will jump to the next input field. Futhermore the form could maybe be submitted by pressing the enter button. The operable keyboard interface could also be implemented for scrolling through a page.

To make [form fields more understandable](https://www.w3.org/TR/WCAG20/#minimize-error) each field should have a label that describes what the input should be. Furthermore it should also check for errors. If an error occurs when filling out the form the field should notify the user which field is wrong and why.

For a screen reader to read the text in the right language the language attribute has to be defined: `<html lang="en">`. This is necessary for visual impaired people to still hear what is on the page.

In de onderstaande link zijn nog meer accessible dingetjes waar naar gekeken kan worden
[http://a11yproject.com/checklist.html](http://a11yproject.com/checklist.html)

## SEO
There are a few HTML5 elements that help define the different parts a website consists of. There are three basic elementsthat divide the page into three parts: 
* `<header>`: The header is positioned at the top of each page and will consist of only a few elements, such as logo, menu and search engine.
* `<main>`: The main of the page consists of all information relevant to the specific page. This can consist of texts, videos, images etc.
* `<footer>`: The footer is placed at the bottom of the page. A footer could be used to show an extra menu, that is less relevant than the main menu, or to link to social media.

The body of the HTMLdocument will then be as follows: 

    <body>
	<header></header>
	<main></main>
	<footer></footer>
    </body>

The elements described below can be used within the header, main and footer.

* `<article>`: An article or blogpost could be wrapped in here.
* `<aside>`: This sections should be used around a sidebar of a page.
* `<figure>`: This element is used to describe a figure, photo, illustration, etc.
* `<figcaption>`: This element is used to define the caption of the figure
* `<hgroup>`: If a page consists of several headers these headers should be wrapped together in the hgroup element. For example a header and subheader.
* `<mark>`: Highlights important text
* `<nav>`: The menu's on the website should be wrapped in a nav tag. The main menu as well as any other menus on the page (for example a footer menu).
* `<section>`: Every new section on the page should be wrapped in a section tag. This to clearify when a new part of text starts.
* `<time>`: Defines the time
* `<video>`: This is used for videos on the website. Using this tag ensures cross-browser compatibility.

The above mentioned elements are a basis to improve the SEO of a website. However a lot more tools can be used to improve the SEO. For Example <a href="http://schema.org/docs/gs.html">schema</a> and metadata.