- Generate tests with Playwright codegen
	- tests created - need to test them out to see if they work
- Security upgrades
- Clean up remote and local branches
- Lint Git workflow check
- Mobile styling
- Add resume link

## Can do these w/o Internet
### Merge tests into main
- pretty self explanatory

### Add resume link
- Will need to add a new route to the site that displays the resume as a PDF
- Add 2 tests
	- one that shows that the link is displayed
	- another that shows the user being properly routed

### Mobile styling
- Remove the "Evan Fisher" in the corner if there's gonna be one on the main page.
- All text should be aligned in center of page, but right aligned
	- headers "About Me", "Project", and "Work Experience" should be centered
- Picture should be after the "I build scalable backend..."
- Contact, resume, and links should be at the very bottom
	- this should probably be a separate component now
- I sort of think each section should be its own component as well
- I would shorten to About, Work, and Project - this can probably all fit in a sticky header at the top, and should probably be the same for the laptop version as well
- Maybe some dividers, but these can also be added in to the laptop version