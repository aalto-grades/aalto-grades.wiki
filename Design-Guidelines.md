
# Design Guidelines

## General Color Palette

| Color name         | Hex Value |
|--------------------|-----------|
| Black              | #000000   |
| Primary            | #3D5AFE   |
| Primary-light      | #EFF3FB   |
| Primary-dark       | #0031CA   |
| Primary-contrast   | #FFF      |
| Secondary          | #96CF99   |
| Secondary-light    | #F1F8F0   |
| Secondary-dark     | #519657   |
| Secondary-contrast | #000      |
| Info               | #FF8F00   |
| Info-light         | #FFC046   |
| Info-dark          | #C56000   |
| Info-contrast      | #000      |
| Hover 1            | #EAEAEA   |
| Hover 2            | #F4F4F4   |
| Hover 3            | #6E6E6E   |
| Info-grey          | #545454   |

## Font Styles

| Name         | Size | Font   | Weight  |
|--------------|------|--------|---------|
| Heading 1    | 48px | Inter  | Regular |
| Heading 2    | 34px | Inter  | Regular |
| Heading 3    | 20px | Inter  | Regular |
| Body 1       | 16px | Roboto | Regular |
| Body 2       | 14px | Roboto | Regular |
| Text input   | 16px | Roboto | Regular |
| Button label | 14px | Roboto | Regular |
| Caption      | 12px | Roboto | Regular |


## Usability and Accessibility

Page organization 
- Page content and layout should adjust to different screen resolutions.
- The critical elements on each page should be visible without scrolling at the most prevalent screen resolution for desktop (1920×1080 according to the Worldwide Screen Resolution Stats from 2021 to 2022).
- The correct JSX elements should be used for their correct purpose as much as possible. 

Graphics 
- All graphics should have understandable names that convey the meaning and the purpose of the graphic. This should also be communicated through ALT text. 

Pop-up windows 
- Pop-up windows and dialogue boxes should have a default action and it should be the most forgiving option.
- Pop-up windows should always be placed on top of the content of a page in such way that a screen reader will recognise and automatically focus on it.

Links 
- The use of links should be avoided. If links are required, they need to be underlined and the link text alone must convey the purpose and function of the link.
- Images should not be used as links.
- All links to external content should open in a new tab.

Forms 
- Required form fields should be indicated with text instead of only using colors or an asterisk (*). 
- The submit button should be as close as possible to the last field in the form. 
- Form errors should be indicated explicitly with text instead of only highlighting the incorrect fields.
- Automatic formatting should be added to form fields if possible.
- Forms should allow the user to backtrack and to review their answers.

Text 
- The color contrast between text and the background should always be in accordance with the WCAG 2.0 guidelines level AA. 
- Text size in the body should never be smaller than 12px.

Keyboard navigation 
- All pages should work when navigated with a keyboard. The elements inside a page should be traversed logically from left to right and from up to down.

Error prevention 
- The user should be asked for confirmation before destructive actions such as deleting.

Visibility of system status 
- Progress indicators should be included for actions that take a long time to complete.
- Popups or messages should be used for indicating sucessful and failed actions.