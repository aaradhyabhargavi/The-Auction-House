# Merger Arena: The Auction House

*An interactive M&A simulation exploring business valuation, acquisition premiums, synergies and the winner's curse.*

You have five companies to acquire, five competing buyers, and one objective: create value for shareholders.

Welcome to the art world's acquisition market. You run **House of Odds**, an investment firm looking to expand its portfolio through a series of acquisitions. Each target comes with a different valuation problem. Some have uncertain standalone values, while others offer strategic synergies that can be estimated more accurately.

The catch? Winning an auction and making a good investment are two very different things. Bid too little and someone else gets the deal. Bid too much and you might end up destroying shareholder value.

## How to Play

    → meet your next acquisition target
    → review its estimated standalone value and potential synergies
    → purchase a second opinion if you want to refine an uncertain valuation
    → choose your bid as a percentage of your estimated valuation
    → compete against five simulated buyers
    → find out whether you won and whether the deal created value
    → repeat across all five auctions
    → review your final results and overall NPV

The auctions follow a **first-price sealed-bid format**: the highest bidder wins and pays the amount they submitted. No second chances.

## The Economics

The simulation brings together a few concepts from corporate finance and auction theory:

- **Business Valuation and Synergies:** A company's value to an acquirer includes its standalone value and the additional value created through synergies.
- **Acquisition Premiums:** Paying above a target's standalone value may be justified by synergies, but excessive premiums can leave little value for the acquiring firm's shareholders.
- **Net Present Value (NPV):** Each acquisition is evaluated based on the value generated relative to its purchase price and applicable fees.
- **Winner's Curse:** In auctions with uncertain valuations, the winning bidder may be the one who has overestimated the target's value the most.

The central idea is simple: winning an acquisition does not necessarily mean creating value through it.

## Results and Simulation

After all five auctions, the game provides:

- A breakdown of each acquisition's standalone value, synergies, purchase price, fees and NPV.
- Total NPV across all five targets.
- The proportion of expected synergies transferred to sellers through acquisition premiums.
- A simulation of thousands of random auctions to evaluate your bidding strategy.

The simulation examines win rates, expected NPV, the proportion of value-destroying wins, and how bidding levels and the number of competing buyers affect the winner's curse.

In other words, it tests whether winning more auctions actually makes you a better investor.

## How the Code Works

The game is built using HTML, CSS and JavaScript, with SVG for data visualisations.

Its main components handle:

- **Target valuations:** Establishes standalone values, valuation uncertainty and potential synergies.
- **Bidding:** Converts your chosen percentage into an actual bid.
- **Auction mechanism:** Simulates rival bids and determines the winner.
- **Deal evaluation:** Calculates acquisition costs, fees and NPV.
- **Monte Carlo simulation:** Runs thousands of hypothetical auctions to evaluate bidding strategies under different conditions.

## Running the Game

No installations or additional dependencies are required.

1. Download or clone the repository.
2. Open the HTML file in a web browser.
3. Start the auction and try not to bankrupt House of Odds.
