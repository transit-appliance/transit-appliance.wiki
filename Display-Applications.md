# Display Applications

Display Applications incorporate the Arrivals Queue Manager and build displays for users.

## Transit Board by Line

Transit Board by Line is our bread and butter display application. It uses the Isotope masonry library to layout arrivals in either a one-column or two-column grid. It can also incorporate a weather indicator and BIKETOWN bicycle share availability.

![](https://github.com/transit-appliance/transit-appliance/blob/main/isotope.png?raw=true)

It orders lines by type of service in this order:

* MAX (color coded)
* Streetcar (color coded)
* Frequent Service (gray background)
* Local Service (white background)

Within each group the arrivals are ordered by line number.

## Wrapper Applications

We have two wrapper applications that load other applications in iframes and 'page' between them. This is helpful in locations where all the available transit will not fit on one page.

Transit Board Horizontal - Typical landscape display

Transit Board Vertical - Use CSS to reorient the screen to a portrait orientation (physical display needs to be rotated 90 degrees clockwise)