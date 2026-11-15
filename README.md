# Table Topics

This project is a set of static assets hosted on github pages to allow the user the ability to make flip cards for using for a toastmaster table topics meetings.

The things that exist in this simple static page

- Flip Cards
    - Cards can be added and removed as needed
    - Cards contain text on both sides and can be flipped to reveal the text on the other side
    - Cards can be moved drag and dropped around the board freely, as well as resized by dragging their
- Title Cards
    - Has all the features the flip cards to but cannot be flipped or chosen by the randomizer
- Randomizer
    - Outputs a number that can be used for choosing a random flip card


Under the hood every card is an item in a array inside a JSON that can be exported or imported.
Save the JSON as part of the browsers session so that if you leave and come back you dont lose your work.
