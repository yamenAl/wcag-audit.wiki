# **Accessibility Report for Van Gogh Museum Website**

![Vangogh-website](https://github.com/user-attachments/assets/a90bbaf2-aa15-494b-8fc0-f2e91f3f6960)
## 1. Lighthouse test:
### * ARIA Issues:
> Elements with ARIA roles like div.main-navigation-mobile-header, ul.main-navigation-mobile-buttons, and a.main-navigation-mobile-logo are missing required child roles, affecting accessibility for screen readers.
![vangogh-website2](https://github.com/user-attachments/assets/f514cf66-2ad3-43c5-b918-27a59dc98767)

> The button.btn-icon is not contained within its required parent element.
![Vangogh-website3](https://github.com/user-attachments/assets/95dd4044-fbef-44d9-85cf-46d316b85931)

* Solution:
> Ensure all ARIA roles have their required children by reviewing the ARIA specification for these elements.
> Correct the button’s parent role for better navigation by assistive technologies.

### * Navigation:
> Heading Structure: The heading hierarchy is not in sequential order, particularly with h3.heading-5.logo-block-title.
![Vangogh-website4](https://github.com/user-attachments/assets/31617347-6569-4e03-a1f4-037fae6d4d43)

* Solution:
> Adjust heading levels to maintain sequential order (e.g., from h2 to h3) to enhance screen reader usability.


## 2. Handmatige tests
### * Problems:
> Tabbing Delay: When you navigate with the keyboard, there's a delay moving from "Bezoek & Tickets" to "Shop," which affects accessibility.
> Screen Reader Issue: The screen reader is reading items from the dropdown menu of "Bezoek & Tickets" even when the menu isn't visible, which confuses users.
> Fixes:
> Screen Reader: Use ARIA attributes (like aria-expanded) to ensure the reader only announces items when the dropdown is visible.

![Vangogh-website4](https://github.com/user-attachments/assets/1d1a2364-1606-4205-9f0c-110b7028f077)

Also When tabbing through the page, the screen reader is reading the items in hidden dropdown menus (like Boeken, Prints, etc.), even though the menus aren’t visually open.
![Vangogh-website4](https://github.com/user-attachments/assets/ea1f1d2e-5d1a-4898-a94a-d4332d8c3cb0)
### Fix:
> Add aria-hidden="true" to these dropdown elements when they’re closed. This will stop the screen reader from reading them. When the user opens the menu, change it to aria-hidden="false". This way, the screen reader only reads what’s visible.

## 3. Passed audits:
* Image elements have [alt] attributes
* Document has a <title> element
* <html> element has a [lang] attribute