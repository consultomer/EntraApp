# Accessibility

## Commitment

I want EntraApp to be usable by everyone, including people who use assistive technologies. This statement covers the web interface of this project.

## Approach

The project aims to follow the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) at level AA where they apply. This includes:

- Semantic HTML with proper headings, labels and landmarks
- Full keyboard navigation with a visible focus indicator
- Text alternatives for meaningful images and icons
- Colour contrast that meets WCAG 2.2 level AA
- Layouts that work when zoomed to 200% and on small screens
- Respect for the `prefers-reduced-motion` setting where animations are used

## Supported Environments

Recent versions of Chrome, Firefox, Safari and Edge, on desktop and mobile, with common screen readers (NVDA, VoiceOver).

## Known Limitations

EntraApp is a personal project and has not had a formal accessibility audit, so some barriers may remain. Known issues are tracked in [GitHub issues](https://github.com/consultomer/EntraApp/issues?q=is%3Aissue+label%3Aaccessibility) with the `accessibility` label.

## Reporting Barriers

If you find something that is hard or impossible to use, please [open an issue](https://github.com/consultomer/EntraApp/issues/new/choose) and describe:

- What you were trying to do
- The page, command or file involved
- The assistive technology, browser and operating system you used

Please add the `accessibility` label if you can. I aim to respond within **7 days**.

Contributions that improve accessibility are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
