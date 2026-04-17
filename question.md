Difference bettwen <div> and <section>

<div>
Meaning: No semantic meaning (pure container)
Purpose: Used for styling or grouping elements when no specific meaning is required

 example;
 <div class="card">
  <h2>Product</h2>
  <p>Description here</p>
</div>


 <section>
 <section> is a semantic element it describe the purpose of the content inside it
 Meaning: Semantic (it describes a part of the page)
 Purpose: Used for grouping related content with a clear theme
 It represents a thematic grouping of content
 Usually has a heading (<h1> - <h6>)

Think of <section> as a chapter in a book

Example;
<section>
  <h2>Our Services</h2>
  <p>We offer web design, branding, and SEO.</p>
</section>

when should you use <div>
You are styling something
You need a layout container
There is no semantic meaning

Example;
<div class="grid">
  <div class="card">Item 1</div>
  <div class="card">Item 2</div>
</div>


use <section> when
Content has a clear topic
 You can give it a heading
It’s part of the document structure

Example;
<section>
  <h2>About Us</h2>
  <p>We are a digital agency...</p>
</section>


ARIA ROLES
ARIA = Accessible Rich Internet Applications
ARIA roles help assistive technologies (like screen readers) understand your UI.
They add extra meaning to elements

EXAMPLE WITHOUT ARIA
<div onclick="openMenu()">Menu</div>

EXAMPLE WITH ARIA
<div role="button" onclick="openMenu()">Menu</div>

4. Purpose of ARIA Roles

ARIA roles are used to:

Improve accessibility
Help blind or disabled users understand your site

Describe UI elements

Tell screen readers:

* “This is a button”
* “This is navigation”
* “This is a modal”

Add missing meaning

When HTML alone is not enough

 When Are ARIA Roles Needed?
Use ARIA ONLY when necessary

 Rule:
“Use native HTML first. Use ARIA only if needed.”

FINIAL SUMMARY
Use <div> for layout and styling
 Use <section> for meaningful grouped content
 Use ARIA roles to improve accessibility, but only when HTML alone is not enough