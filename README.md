![Tram Rush — pixel art of a Melbourne tram crossing the river at sunset](cover.png)

# Tram Rush

Drive a tram through a pixel-art Melbourne at sunset. The tram speeds up at every stop and the green target gets smaller. Land within one metre of the marker at all five stops to score **1,000 points**.

**[Download the game](https://github.com/Kithmina107/tram-rush/raw/refs/heads/main/tram-rush.zip)** · [View the source](index.html)

## Play offline

1. Download the ZIP, unzip it and open `index.html` in your browser.
2. Select **Start run**. The tram drives itself.
3. When the white line reaches the green zone, hold **Space** or the **Hold to brake** button. Aim for the middle. Release early to accelerate again.
4. Select **Next stop** to continue. Use **P**, **Esc** or the pause button to take a break.

The tram bell is optional. Your best score stays in your browser when local storage is available. No sign-in, tracking or network connection is required.

## How it works

The game runs in one HTML file using JavaScript, CSS and Canvas. The buildings, river, bridge and tram are drawn in code. Each scenery layer moves at its own speed to create depth.

The white line predicts where the tram will stop if you start braking now. The calculation uses the current speed squared divided by twice the braking deceleration. Doubling your speed quadruples your stopping distance.

The route is fictional. The game is inspired by Melbourne's trams and the Yarra River.
