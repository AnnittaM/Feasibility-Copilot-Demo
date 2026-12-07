# Feasibility-Copilot-Demo
Submission to the UCT Claude Buildathon Showcase, December 2026.**
Category: Climate and Sustainability.
The Feasibility Copilot screens an infrastructure project summary against six lender checkpoints in minutes, and every point it marks as covered must quote the source text. Plain code then checks that the quote really exists.

## Demo video
https://vimeo.com/1253217839?fl=pl&fe=sh

## The problem
Billions of dollars in African rail and infrastructure projects stall before financial close because reviewing pre-feasibility studies for technical, ESG, and regulatory gaps takes months. I built a Feasibility Copilot with Claude to cut that bankability screening from weeks to minutes.

## What it does
First, a readiness review. I paste a pre-feasibility summary and it checks it against six areas a lender looks at: demand, technical, financial, legal, environmental and social, and delivery.
Where something is missing, it says so and doesn't invent it. This area is marked as a gap.
I can ask it to draft a missing section, and the draft keeps [INPUT NEEDED] where facts are absent, so a person has to supply them.
Second, a screen of station areas. It pulls public OpenStreetMap data within 800 metres and scores each area on density, diversity of destinations, anchors like hospitals and schools, and connections. The weights are shown on the page so nobody mistakes it for a ridership forecast.
The corridor is fictional: real towns, illustrative station positions. It's for ordering where to look first, not for investment decisions.

## How it was built
This Copilot was built using Node.js and Express, with the Anthropic API (Claude) for the reviews. I designed the checkpoints, the quote rule and the corridor scoring from my civil engineering and project management background, and built and tested the code with Claude as a coding partner.

## Testing
- Quote checker unit tests.
- Repeatability, "less text never scores better" and "junk text is never green" tests for the AI review.
- Corridor scorer: 20,000 simulated catchments with no invalid scores; the top station stayed the same in about 96% of corridors when weights moved by 30%; a load test of 100 mixed requests passed.

## Honest limits
- AI review accuracy is still being measured against expert reviews.
- The corridor score is a screening index, not a ridership forecast.
- Demonstrated on fictional data only. Specialists must verify every finding.

## Contact
Annitta Musendo, UCT.
msnchi009@myuct.ac.za

