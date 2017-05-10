# Website guidelines

## SEO
* HTML gebruik (search engine)

Within the HTML `<body>` element three main tags are placed, namely:
* `<header>`: To specify the header/banner of the page. In this section the navigation, logo, site name etc. can be placed.
* `<main>`: The main of the page consists of all information relevant to the specific page. This can consist of texts, videos, images etc.
* `<footer>`: The footer is placed at the bottom of the page. A footer could be used to show an extra menu, that is less relevant than the main menu, or to link to social media.

Inside of these three HTML tags all other HTML tags can be placed. The most known and important ones are: 
* `<h1>` -  `<h6>`: each header will be described using this element
* `<title>`: to describe the name of the website (if it has less than 75 characters the whole title will be displayed by search engines)
* `<p>`: for each paragraph of text
* `<ul>`: for unordered lists (menu)
* `<ol>`: for ordered lists

HTML5 provides some semantic tags that will also improve SEO, such as:
* `<article>`: An article or blogpost could be wrapped in here.
* `<aside>`: This sections should be used around a sidebar of a page.
* `<figure>`: This element is used to describe a figure, photo, illustration, etc.
* `<figcaption>`: This element is used to define the caption of the figure
* `<hgroup>`: If a page consists of several headers these headers should be wrapped together in the hgroup element. For example a header and subheader. All `<h1>` - `<h6>` headers can be placed within this element.
* `<mark>`: Highlights important text
* `<nav>`: The menu's on the website should be wrapped in a nav tag. The main menu as well as any other menus on the page (for example a footer menu).
* `<section>`: Every new section on the page should be wrapped in a section tag. This to clearify when a new part of text starts.
* `<time>`: Defines the time
* `<video>`: This is used for videos on the website. Using this tag ensures cross-browser compatibility.

The `<header>` and `<footer>` elements can also be used within an `<article>`. The `<header>` then contains the title of the article, the subtitle if present, and an introductory paragraph. The `<footer>` element contains authorship information, copyright information, contact information, sitemap, back to top links, and related documents.

Other HTML elements, such as `<div>` elements, can ofcourse be used as well. But they are not essential to improving SEO.

There are a lot of other ways to improve SEO, but HTML is the foundation.


## Disabilities
* http://a11yproject.com/checklist.html
People with disabilities should also be able to use a website. To help them some rules should be applied to the website to make it accessible to everyone.

### Visual Disability
People with a visual disability could be blind or have impaired vision. To make sure they will be able to either see the website or use a screen reader to read the content of the website the following rules have to apply to the website:
* The website should be fully functional up to 200% zoom
* Figures should have captions, this way a screen reader can read the caption and people still know there is an image and what it displays

#### [Screen reader gebruik](http://webaim.org/techniques/screenreader/) 
* `<html lang='en'>` specificeer de taal
* use headings `<header>` to outline the content of the page
* good use of HTML sectioning elements (same as for SEO)
* provide images with an alt text, if not provided the name of the image should make sense
* tables should contain column/row headings
* add labels to form fields

### Audio
* wat te doen met filmpjes (en spraakopnames)?????

### Mobiliteit
* keyboard functionaliteiten (tab scroll)

## Opbouw HTML elementen
* opbouw menu
* content
* header
* footer

## Responsive

















# Styleguide Basics
blinden (wat moet er allemaal voorgelezen worden (bepalen aan de hand van tag/class/id))
tab scroll
form wel of geen label/placeholder
waar mag h1 gebruikt worden etc.
responsive
plaatjes een hover titel of niet?
aria/rules

## Accessible for people with disabilities
To make the site accessible for people with disabilities there is a lot that can be done. On <a href="https://www.w3.org/TR/WCAG20/">Web Content Accessibility Guidelines (WCAG) 2.0</a> there are a lot of guidelines to help make the site more accessible for people with a lot of different disabilities, such as audio and visual disabilities.

Guidelines for people with mobility impairments:
* Make the site operable through a keyboard interface
* The tab scroll function in is the most important one. Then people will scroll through the site by using their tab.


One way to make the site more accessible is to make the content of the site [operable through a keyboard interface](https://www.w3.org/TR/WCAG20/#keyboard-operation). For example, a form could be accessible by pressing the tab button. When clicking the tab the focus will jump to the next input field. Futhermore the form could maybe be submitted by pressing the enter button. The operable keyboard interface could also be implemented for scrolling through a page.

To make [form fields more understandable](https://www.w3.org/TR/WCAG20/#minimize-error) each field should have a label that describes what the input should be. Furthermore it should also check for errors. If an error occurs when filling out the form the field should notify the user which field is wrong and why.

For a screen reader to read the text in the right language the language attribute has to be defined: `<html lang="en">`. This is necessary for visual impaired people to still hear what is on the page.

In de onderstaande link zijn nog meer accessible dingetjes waar naar gekeken kan worden
[http://a11yproject.com/checklist.html](http://a11yproject.com/checklist.html)

## SEO


The above mentioned elements are a basis to improve the SEO of a website. However a lot more tools can be used to improve the SEO. For Example <a href="http://schema.org/docs/gs.html">schema</a> and metadata.