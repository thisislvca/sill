**The Apps list's last rows scroll clear of the software keyboard (2026-12-31, branch `apps-list-above-keyboard` from main at 6861903).**
The keyboard lay over the list's foot, and with rows that all fit the list's box they could not be scrolled at all (iPad upright, after a tap on search).
`docs/larger-picture-plan.md` (R2) had noted a result under the keyboard with Larger Picture off.
What the keyboard covers of the list is now a margin under its last row (`KeyboardEdge.top`, the frame turned into the window's; a floating keyboard counts for nothing), so the box stays as it is.
Checked, iOS 27.3 simulator, mock data, scripted swipes: iPad Pro 13" upright, in a narrow window and in a wide one (the sideways layout), iPhone 17 upright, its Larger Picture as before, no gap once the keyboard is hidden.
Not checked: a device, a rotated iPad, a floating keyboard.
