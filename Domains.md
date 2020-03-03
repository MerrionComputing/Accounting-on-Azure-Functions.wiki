There are three **domains** in this example application - Market, Fund and Investor.

Each domain is implemented as its own serverless application and communication between them is based on a "no privileged access" rule - i.e. the applications / domains may only communicate with each other via their public API.

# Market domain 
For instrument identifiers, prices, exchange rates, exchanges and so on that are information generally available on the market.

# Fund
For tracking the performance, holdings and fees of a fund.

# Investor
For tracking the individual investor's interactions with one or more funds.
