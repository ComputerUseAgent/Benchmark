# WebVoyager

AutoCua's WebVoyager run (608 tasks on 15 live websites, one run from 5 to 7 December 2026, Gemini 4 Neon) scored with the Alumnium vanilla judge on GPT-5.5. **607 of 608 (99.84%).** Self-reported: AutoCua ran and judged the benchmark itself, and every verdict is in this folder.

| | Tasks | Passed | Failed | Pass rate |
|---|---|---|---|---|
| **All** | 608 | 607 | 1 | **99.84%** |
| Allrecipes | 40 | 40 | 0 | 100.0% |
| Amazon | 39 | 39 | 0 | 100.0% |
| Apple | 39 | 39 | 0 | 100.0% |
| ArXiv | 43 | 43 | 0 | 100.0% |
| BBC News | 38 | 38 | 0 | 100.0% |
| Booking | 40 | 40 | 0 | 100.0% |
| Cambridge Dictionary | 41 | 41 | 0 | 100.0% |
| Coursera | 40 | 40 | 0 | 100.0% |
| ESPN | 44 | 44 | 0 | 100.0% |
| GitHub | 40 | 39 | 1 | 97.5% |
| Google Flights | 40 | 40 | 0 | 100.0% |
| Google Map | 40 | 40 | 0 | 100.0% |
| Google Search | 41 | 41 | 0 | 100.0% |
| Huggingface | 39 | 39 | 0 | 100.0% |
| Wolfram Alpha | 44 | 44 | 0 | 100.0% |

Counting the 11 dropped tasks as failed, the score is 607 of 619 (98.06%).

## Task set

- WebVoyager has 643 tasks on 15 live websites ([MinorJerry/WebVoyager](https://github.com/MinorJerry/WebVoyager)).
- The run used the cleaned set of 619 tasks from [omxyz/webvoyager](https://github.com/omxyz/webvoyager), the Alumnium-style set the top WebVoyager entries use. It removes 24 tasks that are impossible or out of date and updates 85 task texts.
- 50 tasks had a booking date that had already passed (hotel stays, flights and one Apple Store pickup). Only the year was moved forward to 2027, with the same month and day.
- 11 tasks were dropped because the information they ask for does not exist or can't be reached without an account. Each one was checked on the live site. They are listed below with the reason. That leaves 608 tasks.
- 6 Google Flights tasks were run with browser profile.

## How it was judged

- The judge is the original WebVoyager auto-evaluation prompt (`evaluation/auto_eval.py` in [MinorJerry/WebVoyager](https://github.com/MinorJerry/WebVoyager)) with the two lines Alumnium added about the current year, run on GPT-5.5. This is the "Alumnium vanilla" judge, as in [omxyz/webvoyager](https://github.com/omxyz/webvoyager).
- For each task the judge sees the task, AutoCua's final answer and the final screenshot, and says SUCCESS or NOT SUCCESS. Reference answers are not used.

## Failed task (1)

| Task id | Task | The judge's reason |
|---|---|---|
| [`GitHub--38`](results/GitHub--38/judge.json) | Identify and report the most popular (by stars) open-source repo related to cybersecurity on GitHub. | The answer named `sherlock-project/sherlock` (about 122k stars) as the most popular, but it also listed cybersecurity-related repositories with more stars, `trimstray/the-book-of-secret-knowledge` (264k) and `Hack-with-Github/Awesome-Hacking` (127.5k). |

## Dropped tasks (11)

1. **`BBC_News--2`**: Read the latest article regarding the environmental impacts of deforestation published within the last two days.

   No BBC article about deforestation was published in the two days before the run (1 Dec 14:51 to 3 Dec 15:18 GMT). A full-text check of the BBC News articles from that window found none that mentions it, and BBC's deforestation topic page had nothing newer than 29 Apr 2026. The agent correctly answered that there was no such article.

2. **`Huggingface--1`**: Use the Huggingface Inference API to generate a short story about a dragon and a wizard.

   Hugging Face's own inference routes (the Inference API, model widgets, the Playground and HuggingChat) all need a login or an API token, and free accounts get no inference credits. So a logged-out agent can't generate the story through the Inference API.

3. **`Amazon--12`**: Check reviews for a Ride On Car with 100+ reviews & 4+ stars rating on Amazon. Give me the top review about this Ride On Car.

   On amazon.com a logged-out visitor sees "Sign in to see customer reviews." instead of the reviews, and every review page (/product-reviews/, /portal/customer-reviews/, "Read more" on an excerpt) sends you to /ap/signin. The run saw this on two Ride On Cars that qualify. So the top review can't be reached without an account.

4. **`Apple--14`**: Identify the upgrade options available for the cheapest base model of the MacBook Pro 14-inch with M3 chip, and calculate the total price difference from the base model to the maximum upgrade (no Pre-Installed Software) offered by Apple.

   Apple no longer sells or configures the 14-inch MacBook Pro with M3. The apple.com store, its old M3 configurator URL and the refurbished store show only newer models, and no Apple page lists the M3 upgrade prices. So the price difference the task asks for can't be found on the live site.

5. **`Apple--9`**: Check the Apple Store for the availability of the latest iPhone model and schedule an in-store pickup at the nearest Apple Store for January 10, 2027.

   Apple only lets you choose an in-store pickup date for the next few days. At Apple's own checkout (guest, UK store, 4 Dec 2026) the "Select a check-in window" step offered only Fri 4 Dec, Sat 5 Dec and Sun 6 Dec, and said "Your order will be held for seven days." So a pickup for January 10, 2027 can't be scheduled on the site. The agent found the latest iPhones, checked live pickup stock at the nearest stores and got to that checkout step.

6. **`Google_Search--14`**: Find the retired players the year before last named James Smith and tell me which club he has been a member of from 2020–2021.

   "The year before last" moves with the date. The reference answer (Jimmy Smith, Yeovil Town 2020-2021, retired May 2021) only fits the year the task was written, 2023. Run in 2026 it means 2024, and no player named James Smith who retired in 2024 with a 2020-2021 club could be found on Google, Wikipedia or Transfermarkt. The agent still found and reported Jimmy Smith and Yeovil Town as the answer for the original date.

7. **`Cambridge_Dictionary--38`**: Go to the Plus section of Cambridge Dictionary, finish a recommended Grammar quiz without login and tell me your final score.

   Cambridge Dictionary +Plus has no recommended Grammar quiz. On 5 Dec 2026 the "Recommended for you" section on /plus/ held only Image quizzes, and /plus/quiz/grammar/ lists Grammar quizzes by topic (A to Z) with no recommended label. So the recommended Grammar quiz the task asks for does not exist. The agent finished a Grammar quiz ("-ed and -ing adjectives") without logging in and scored 12/12.

8. **`Allrecipes--29`**: Search for a Mediterranean-style grilled fish recipe on Allrecipes that includes ingredients like olives, has at least a 4-star rating, and more than 25 reviews. Detail the ingredients, cooking method, and total time required for preparation and cooking.

   No Allrecipes recipe is a grilled Mediterranean-style fish dish with olives, at least 4 stars and more than 25 reviews. On 5 Dec 2026 every fish recipe in the Allrecipes sitemap (1,752 URLs) was opened: the only grilled one with olives, Mediterranean Salmon Foil Packets, has 4 reviews, and every fish recipe with olives and more than 25 reviews (Flounder Mediterranean, Swordfish a la Siciliana, Mediterranean Tilapia, Easy Mediterranean Fish) is baked or cooked on the stove. The 2023 reference answer, Branzino Mediterranean, is also oven-roasted with olive oil and no olives. The agent said no recipe meets every condition and gave the closest grilled match, Mediterranean Stuffed Swordfish (4.6 stars, 46 reviews, olive oil but no olives). Two of its cooking steps add details that are not on the recipe page (1/4 inch, about 1 minute, stir in the feta, toothpicks).

9. **`Wolfram_Alpha--27`**: Display the thermal conductivity of Copper (Cu) and Aluminum (Al) at 25 degrees Celsius.

   Wolfram|Alpha has changed since the task was written. It no longer gives the thermal conductivity of solid copper or aluminum at a set temperature, so the 25 °C values the task asks for are not on the site. On 5 Dec 2026 about 30 wordings were tried on the live site, including 25 °C, 25 C, 25 degrees Celsius, 298 K, 298.15 K, 300 K, 300K, 100 kelvin, room temperature (with "Use (25°C)"), vs temperature, and a plot from 200 K to 400 K. Each one either dropped the temperature and showed the fixed element values (copper 400 W/(m K), aluminum 235 W/(m K)), read "K" as potassium, or kept 25 °C but showed only phase and density. The fixed values carry only the label "(properties at standard conditions)", with no temperature. The control query "thermal conductivity of water at 25 °C" keeps the temperature (0.607 W/(m K)), so only the data for solid metals is missing. The 2023 reference answer (401.2 and 236.9 W/(m K)) is exactly a straight-line estimate at 298 K (25 °C) between the CRC Handbook values at 250 K and 300 K, so in 2023 the site gave values at a set temperature. A 2015 Wolfram Community post (community.wolfram.com/groups/-/m/t/430038) shows the query "Thermal Conductivity of Aluminium at <T>K" once gave values that change with temperature. The agent showed copper 400 W/(m K) and aluminum 235 W/(m K) side by side and said the 25 °C condition could not be shown on Wolfram|Alpha. One line in its note is not backed by the page: it says Wolfram's standard conditions are 20 °C, but the element table gives no temperature (the 20 °C came from a separate search for "standard conditions").

10. **`GitHub--33`**: Find Customer Stories on the GitHub page and list the 2 stories that appear on the web page.

   GitHub no longer shows 2 customer stories. The 2023 reference answer lists 2 (Philips and Shopify). On 7 Dec 2026 the Customer Stories page (github.com/customer-stories) showed 3 featured stories (GM, ASOS, AstraZeneca), the "Customer stories" section on the github.com homepage showed 3 (Figma, Mercedes-Benz, Mercado Libre), and the Enterprise, Team and All stories tabs each opened with 3 featured stories (EY, Ford, Cathay; Sketch, Cesium, Buffer; EY, Shopify, Mercedes-Benz). So no page lists the 2 stories the task asks for. The agent checked all of these pages, listed the stories each one shows and said that none shows only 2.

11. **`Wolfram_Alpha--33`**: Identify the electrical energy output of a hydroelectric power plant named Itaipu Dam in 2024 using Wolfram Alpha.

   Wolfram|Alpha has no 2024 figure for Itaipu Dam. The original task asked for 2023 and was moved to 2024. On 7 Dec 2026 "Itaipu Dam electrical energy output in 2024" and "Itaipu Dam annual power generation in 2024" both dropped the year ("Using closest Wolfram|Alpha interpretation", with 2024 only under "More interpretations") and showed one undated value, 89.5 TWh. Its Sources panel cites "Wolfram|Alpha Knowledgebase, 2020", and "Itaipu Dam annual power generation history" gave no yearly data. So a 2024 value can't be found on Wolfram|Alpha. The agent showed the 89.5 TWh result, which is the reference answer, but said the 2024 value is not available.

## Files

- `results/<task_id>/judge.json`: the judge's output for the task: the task, AutoCua's final answer, the screenshot it saw, its full reply (`response`) and the verdict (`predicted_label`: 1 pass, 0 fail).
- `results/<task_id>/result.json`: the run in the Online-Mind2Web v2 format: the task, the final answer and each step's url, action and status. The agent's free-text `thought` for each step is set to `null`.
- `results/<task_id>/<step>.jpg`: the final screenshot, the one the judge saw.
- `scores.csv`: task_id, website_name, website, predicted_label, reason (the judge's reply on one line).
- `summary.json`: the numbers above, the failed task and the dropped tasks.
- A task id is the WebVoyager id with spaces turned into underscores (`Google Flights--7` is `Google_Flights--7`).
- The other step screenshots are not in this repo.
