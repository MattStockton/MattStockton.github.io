---
layout: single
title: "A Reading List on the AI Training Data Business"
excerpt: "Recent articles, podcasts, and posts on selling company data, building training environments, and what AI labs buy."
category: "AI Strategy & Leadership"
tags: ["training-data", "evals", "reinforcement-learning", "reading-list"]
---

I've noticed more interest in the AI training data business lately, and there's been some good content on how it works. I still feel like we're very early here. I wanted to pull together a few links for folks who want to learn more.

These are articles, podcasts, and posts I saved or wrote. Most are from this fall, plus a few earlier pieces that explain the basics well.

## Start here

- **[What Frontier Labs Buy: Handshake AI on Latent Space](https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/what_frontier_labs_buy_a_data_deep_dive_with_handshake_ai_garrett_lord_team)** · November, podcast. Concrete examples across finance, biology, and safety. Start at **5:15** for what suppliers build and **13:07** for how labs buy data.

- **[The corpus is the economy - Yoni Rechtman](https://x.com/yrechtman/status/2118720466261000395)** · November, article. Based on 60+ calls with brokers, lab buyers, and data companies. The market has no standard unit or price yet, and he cites a 2 to 5x spread between a raw corpus and the tasks built on it. Covers the bull and bear cases for the business.

- **[An FAQ on reinforcement learning environments - Epoch AI](https://epoch.ai/gradient-updates/state-of-rl-envs)** · January, article. Chris Barber and JS Denain interviewed 18 people at environment startups, neolabs, and frontier labs. Explains what environments and tasks are, how labs use them, and what they cost. The ballpark is $200 to $2,000 per task, with contracts often six to seven figures per quarter.

## Expert data and environments

- **[Scaling experts to build knowledge-work environments - Hatchery](https://hatchery.build/blog/scaling-experts-to-build-hundreds-of-knowledge-work-environments)** · Shared in November, article. How a team combines legal experts with synthetic data generation to create realistic tasks and grading criteria. They got expert time down from about 5 hours per task to about 1.

- **[Scale AI CEO Jason Droege on Lenny's Podcast](https://x.com/lennysan/status/1976329447231115410)** · October 2025, podcast. A single task can now take a PhD or senior professional hours. He also covers where frontier labs are heading and why most enterprise data is useless for training models.

- **[The RL Environment Business - Elliot Arledge](https://x.com/elliotarledge/status/2032753593535574433)** · March, article. How labs contract small teams to build environments, and why the grader is the hard part. He says up front that this is inferred from public information.

- **[Introducing Tenet - Harvey](https://x.com/harvey/status/2090454750059958440)** · August, post. An example of a buyer outside the labs. Harvey post-trained an open model on public legal data, synthetic data, and human expert data.

- **[A benchmark map of the US economy - Mercor](https://www.mercor.com/research/labor-index/benchmark-map/)** · Shared in October, interactive research. Maps AI benchmarks to occupations. Only 208 of 923 US occupations are covered. Mercor sells expert data, so read it as their case for demand. Their essay [The Economy will Become an RL Environment Machine](https://www.mercor.com/blog/the-economy-will-become-an-rl-environment-machine/) makes the argument directly.

## Selling company data

- **[AI's New Training Data: Your Old Work Slacks And Emails - Forbes](https://www.forbes.com/sites/annatong/2026/04/16/ais-new-training-data-your-old-work-slacks-and-emails/)** · April, article. Anna Tong reports on shut-down companies selling their Slack, email, and Jira archives. One 13-year-old company received "hundreds of thousands of dollars." Also covers the employee privacy concerns.

- **[Agent traces are the new oil - Sam Liu](https://x.com/samzliu/status/2103613396625367437)** · September, article. Why records of agent actions, errors, and human feedback can become training material, and the work required to make them useful.

- **[How to Capitalize on the Data Broker Trend - Mitchell Keller](https://x.com/MitchellKeller_/status/2110123888147599832)** · October, article. A concrete account of finding companies with historical records and introducing them to buyers. Promotional; includes referral links.

## Open questions

- **[Tenex on Latent Space](https://www.latent.space/p/tenex)** · October, podcast. At **16:42–19:08**, Alex Lieberman questions whether enterprises will become major training-data customers as general models improve and get cheaper.

- **[Why are data companies making so much money? - Sara Hooker](https://x.com/sarahookr/status/2110686849731604667)** · October, post. A response to Gokul Rajaram's post about a data company that went from zero revenue to $80M a month in under a year. Her answer is that labs lack access to the products and workflows where people work.

## More

- **[A reading list on data and RL environments - Austen Allred](https://x.com/Austen/status/2095668180265869321)** · September, post. Links on environment costs, evaluations, and what labs purchase. Some underlying sources are older.

- **[My note on data generation companies](https://x.com/mstockton/status/2121750278395330859)** · November, post. I quote Nicolas Bustamante on data generation companies selling to AI labs. The more I learn about how this works, the more I agree with him.
