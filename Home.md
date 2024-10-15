# **Accessibility Report for Van Gogh Museum Website**

![Vangogh-website](https://github.com/user-attachments/assets/a90bbaf2-aa15-494b-8fc0-f2e91f3f6960)
1. ## Lighthouse test:
1.1. ### ARIA Issues:
> Elements with ARIA roles like div.main-navigation-mobile-header, ul.main-navigation-mobile-buttons, and a.main-navigation-mobile-logo are missing required child roles, affecting accessibility for screen readers.
![vangogh-website2](https://github.com/user-attachments/assets/f514cf66-2ad3-43c5-b918-27a59dc98767)

> The button.btn-icon is not contained within its required parent element.
![Vangogh-website3](https://github.com/user-attachments/assets/95dd4044-fbef-44d9-85cf-46d316b85931)

* Solution:
> Ensure all ARIA roles have their required children by reviewing the ARIA specification for these elements.
> Correct the button’s parent role for better navigation by assistive technologies.

1.2. Navigation:
> Heading Structure: The heading hierarchy is not in sequential order, particularly with h3.heading-5.logo-block-title.
![Vangogh-website4](https://github.com/user-attachments/assets/31617347-6569-4e03-a1f4-037fae6d4d43)

* Solution:
> Adjust heading levels to maintain sequential order (e.g., from h2 to h3) to enhance screen reader usability.


## 2. Handmatige tests
###2.1. Problems:
> Tabbing Delay: When you navigate with the keyboard, there's a delay moving from "Bezoek & Tickets" to "Shop," which affects accessibility.
> Screen Reader Issue: The screen reader is reading items from the dropdown menu of "Bezoek & Tickets" even when the menu isn't visible, which confuses users.
> Fixes:
> Screen Reader: Use ARIA attributes (like aria-expanded) to ensure the reader only announces items when the dropdown is visible.

![Vangogh-website4](https://github.com/user-attachments/assets/1d1a2364-1606-4205-9f0c-110b7028f077)



