# Day 05 - Forms, Pseudo-classes & CSS Transitions

## Pseudo-classes — what are they
A pseudo-class targets an element in a specific STATE.
Syntax: selector:pseudo-class { }

### The ones you will use every day
:hover        — mouse is over the element
:focus        — element is clicked/tabbed into (inputs, buttons)
:active       — element is being clicked RIGHT NOW
:visited      — link has been visited before
:nth-child(n) — target the nth child element
:nth-child(even) / :nth-child(odd) — alternate rows
:first-child  — first child of its parent
:last-child   — last child of its parent
:not(x)       — every element EXCEPT x
:placeholder-shown — input currently showing placeholder text
:invalid      — input value fails browser validation
:valid        — input value passes browser validation
:disabled     — disabled input or button

## CSS Transitions
transition: property duration timing-function delay;

### Most used values
transition: all 0.3s ease;              — smooth all properties
transition: background-color 0.3s ease; — only background
transition: transform 0.4s ease;        — only transform

### Timing functions
ease        — slow start, fast middle, slow end (most natural)
linear      — constant speed
ease-in     — slow start
ease-out    — slow end
ease-in-out — slow start AND slow end

### Transform values used in transitions
translateY(-8px)    — move up 8px
scale(1.05)         — grow 5%
rotate(360deg)      — full spin
translateX(10px)    — move right 10px

## HTML Forms — input types
text        — plain text
email       — validates email format
password    — hides characters
number      — numeric only
tel         — phone number
checkbox    — tick box (multiple can be selected)
radio       — select one from a group (same name= attribute)
select      — dropdown menu
textarea    — multi-line text
range       — slider
date        — date picker

## Form attributes
required          — field must be filled
minlength="n"     — minimum character count
maxlength="n"     — maximum character count
min="n" max="n"   — for number inputs
placeholder       — hint text shown when empty
novalidate        — disable browser validation (use your own JS)

## What I built today
- :hover, :active, :nth-child, :first-child, :last-child demos
- 6 transition cards (scale, lift, color, border, shadow, rotate)
- Complete contact form with 10 input types
- :focus styles on all inputs
- :valid and :invalid visual feedback
- 6 button styles with all states