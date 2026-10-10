---
permalink: /news/
title: "News"
---
## August 2026
August has been a busy month as EDSI prepares processing our 2nd year of data collection and preparing for our third! That said, time was still found to share some exciting news and updates from the past month.

### AIME-Con 2026
Excited to share that I will be presenting 3 works at AIME-Con 2026 in Pittsburgh this October! The conference is a gathering of researchers, educators, and practitioners interested in the intersection of AI and measurement in education.

The three works I will be presenting are:
  1. A paper with Ben Domingue on using LLMs to measure item difficulty for Item Response Warehouse datasets using paired comparisons and my new Python package, [**pairadigm**](https://github.com/mlchrzan/pairadigm).
  2. A innovation demonstration on **pairadigm**!
  3. A paper on Using AI to Measure Student Mathematical Competencies from Classroom Discourse with Jing Liu and Heather Hill.

It'll be my first time presenting at AIME-Con and I'm excited to share my work with the community. It'll also be my first time in Pittsburgh, so send any recs! 

### Unapologetically Black Unicorn Podcast
I had the pleasure of being interviewed by Keris Myrick on the Unapologetically Black Unicorn podcast this month! We discussed my path to data science, my current work on AI for equity in education, and my thoughts on where the industry currently is and is heading, including some common critiques. It was a great conversation and I hope you enjoy it and would love to hear what you think! You can listen to the episode [here](https://open.spotify.com/episode/2V7pjoSIwLOCZSON5Afhsk?si=qrI61QlFQ0yG3Hsg4vdRWA).

<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/episode/2V7pjoSIwLOCZSON5Afhsk?utm_source=generator&si=5df718dcdb584efe" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

### Maryland Association of Counties (MACo) 2026 Presentation
This month I was invited to present at the Maryland Association of Counties (MACo) 2026 conference in Ocean City, MD and to discuss where edtech and generative AI are at in the present "techlash" moment and where its headed in the next 5 years. I appreciated the opportunity to share the current research as well as my hopes for what edtech can and can't get us in education to folks who are making decisions that impact students and families across the state. You can see my slides from the presentation [here](https://docs.google.com/presentation/d/1a0j2C0Vz8E-zyhvhP9-R_J6Y1Ma6Yz63R2XhXj2vGzE/edit?usp=sharing). 

Mili also loved getting to sniff the sunrise at the beach!

<div style="display: flex; gap: 10px; justify-content: space-between; margin: 1.5em 0;">
  <img src="{{ 'assets/images/events/mili_ocean_city.jpg' | relative_url }}" alt="Mili on the Ocean City beach" style="width: 49%; border-radius: 4px;">
  <img src="{{ 'assets/images/self/events/me_ocean_city.jpg' | relative_url }}" alt="Selfie of Michael Chrzan in Ocean City" style="width: 49%; border-radius: 4px;">
</div>

## July 2026
I'm excited to share that I will be presenting as part of the  Society for Research on Educational Effectiveness (SREE) Research Methods Webinar Series: Focus on AI this month!

On **July 14, 2026, at 11:00 AM ET**, I’ll be leading the 3rd webinar in the series: Introducing pairadigm: A Coding package for Measurement of Scalar Constructs Using Large Language Models.

In the session, we'll go over pairadigm, a Python package I've been developing designed to leverage LLMs for pairwise text annotation and the scalar measurement of complex constructs. I'll share some of the history and literature inspiring the package and also demonstrate why paired comparisons are such an improvement for annotation, broadly, and how the package works. I'm also working on some updates that I hope to roll out in the session 😎

Learn more and register [here](https://www.sree.org/ai-series26).

![Research Method webinar series (4)](/assets/around_the_site/Copy of Research Method webinar series (4).webp)


## June 2026

### EmoPair
This month, we're sharing our first public repo and resources from [EDSI](https://www.edsi.umd.edu/)! These are all related to my work on [pairadigm](/projects/tool-development/) and is the first full demonstration of the power of the pipeline the package enables.

- **EmoPair (Dataset)**: An open-source textual affect dataset that updates the EmoBank corpus by reframing continuous Valence-Arousal-Dominance (VAD) measurement into a scalable, LLM-driven pairwise comparison framework, successfully increasing manual inter-rater reliability from ~0.58 up to 0.89. Available [on Github](https://github.com/EDSI-UMD-College-Park/EmoPair).

- **Reward-EmoPair (Hugging Face Model)**: An open-source 355M-parameter RoBERTa-large reward model optimized with a multi-task pairwise decision framework to evaluate text-based emotional intensity, achieving high pairwise classification accuracies of 85.37% on Arousal and 77.03% on Dominance to significantly outperform legacy baselines. Available [on Hugging Face](https://huggingface.co/edsi-umd/Reward-EmoPair).

- **PERT-EmoPair (Hugging Face Model)**: An open-source Prompted Emotion Regression Transformer (PERT) model fine-tuned on a RoBERTa-large encoder backbone. Leverages natural language cloze prompts to map input text directly onto continuous emotional scales. Available [on Hugging Face](https://huggingface.co/edsi-umd/PERT-EmoPair).

![emopair radar](/assets/around_the_site/emopair_radar.png)

### New Preprint

Our preprint for "Multimodal Speaker ID in Classroom Environments" has been posted to arXiv (my first arXiv post, momma I made it)! Check it out [here](https://arxiv.org/abs/2606.13712) and let me know what you think.

## May 2026

I got to return to The Farm to present two projects at the Stanford Education Data Science Conference this May! The accepted works - "The Language of Closure" and "Multimodal Speaker ID in Classroom Environments" - are detailed in my Projects section. "The Language of Closure" has been posted as an [EdWorkingPaper preprint](https://edworkingpapers.com/ai26-1420) as well. 

It was great seeing so many friends and colleagues.

<div style="display: flex; gap: 10px; justify-content: space-between; margin: 1.5em 0;">
  <img src="{{ '/assets/images/events/00142-20260527%20EDS%20Conference.JPG' | relative_url }}" alt="EDS Conference Presentation 1" style="width: 49%; border-radius: 4px;">
  <img src="{{ '/assets/images/events/00247-20260527%20EDS%20Conference.JPG' | relative_url }}" alt="EDS Conference Presentation 2" style="width: 49%; border-radius: 4px;">
</div>

## March 2026

March has been a big month! 

### Two New EdWorkingPapers!
I've published two new working papers, now available on Annenberg's site. 

In the first paper, ["The Language of Closure: Examining Racial Differences in How A Community Discusses School Closure Metrics"](https://edworkingpapers.com/ai26-1420), we examine to what extent race related to community members feedback for a large urban school district's closure metric decision process. Using BERTopic, a neural topic modeling approach, we analyzed 4,159 suggestions from 2,006 community members and identified 14 coherent topics that capture community priorities. We found significant difference in some topics' prevalence by race. Furthermore, when we examined the topic outliers we found that White respondents were significantly more likely to provide suggestions that fell outside of community-wide themes. We discuss in the paper some implications for our partner district as well as other districts engaging in similar closure work. 

The second is the paper I presented at AEFP 2026, ["A Sandbox for Hard Choices: Using Simulation to Explore School Closure Scenarios and Their Consequences"](https://edworkingpapers.com/ai26-1440). In this paper we worked with a large urban school district to help them optimize their school closure process for both fairness and efficiency and analyzed 7 closure policies across 5,040 simulated scenarios. We found that (1) equity safeguards materially improve proportionality, but they come with lower cost savings and fewer seats removed, (2) common closure criteria such as enrollment and academic performance are weak tools for achieving both efficiency and fairness (3) rank ordering matters a lot, the sequence used to evaluate schools can substantially change the final closure scenario and (4) there existed a composite ordering rule that combines academic, operational, and equity information performs best overall in meeting the district's goals.
The code for the scenario generation algorithm is available in the [project repo](https://github.com/mlchrzan/sim-closure-scenarios).

![AEFP Session Candid 2]({{ '/assets/images/self/events/aefp session candid 2.jpg' | relative_url }})

### AEFP 2026
I'm excited to present ["A Sandbox for Hard Choices: Using Simulation to Explore School Closure Scenarios and Their Consequences"](https://www.canva.com/design/DAHAAS7qld0/DvMIACCMj0_yHAHS5Caw9Q/edit?utm_content=DAHAAS7qld0&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) at the Association for Education Finance and Policy (AEFP) conference, a new paper examining a policy sandbox approach for examining school closure policies written with my co-author and advisor Dr. Francis A. Pearman, II at Stanford University.

I'm also honored to be chairing a session at the conference. “LLMs for Qualitative Coding and Measure Development” featuring work from researchers at Brown, Stanford (Go Trees!), UT-San Antonio, and the University of Michigan (Go Blue!). 

The session will take place 10:00am-11:30am, Thursday March 19th. Paper titles are below. 

- "Using large language models in qualitative analysis: Do LLMs match human insights into teachers’ career decisions?" by Andrew M Camp, Kate Donohue, John Papay, Emily Qazilbash, Macy Brammer
- "Moving past human labels: Best practices for annotating conversational data" by Julian Bernado, Ana T Ribeiro, Xander Beberman, Susanna Loeb
- "Items and Long-Run Outcomes: How to Measure Achievement and What Drives It" by Jonathan Moreno-Medina, Eric Nielsen, Viviana Rodriguez
- "Measuring the Occupational Content of College: A Multidimensional Framework for Labor Market Alignment" by Linday S Leasor


## July 2025

Published working paper: ["Deeper Roots Before the Storm: Utilizing Machine Learning to Alert School Districts of Permanent School Closures"](https://doi.org/10.26300/qpvx-jv29) with Francis A. Pearman, II and Benjamin W. Domingue (EdWorkingPaper: 25-1210, Annenberg Institute at Brown University).

## June 2025

Graduated from Stanford University with M.S. in Education Data Science (GPA: 4.1). Specialized in causal methods, measurement, networks, and natural language processing.

## April 2025

Started position as Data Scientist at the Center for Educational Data Science and Innovation (EDSI) at the University of Maryland, College Park. Leading research initiatives on AI for equity in education.

Presenting "Foregrounding equity in school closures, mergers, and co-locations" at the American Educational Research Association (AERA) Annual Meeting in Denver with co-authors Khanna, R., Pearman, F. A., Wentworth, L. P., Kim, M., & Lau-Smith, M.

## March 2025

Two of my dear friends from Stanford and I were featured on an EdTech Insiders episode, [The Promise and Perils of AI in Education](https://open.spotify.com/episode/3TGBRcA9IXlFxKpdkXIZrq), where we got to discuss our current work in our program. Check it out below! 

<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/episode/3TGBRcA9IXlFxKpdkXIZrq?utm_source=generator&t=0" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

## September 2024

Completed data science contract work with San Francisco Unified School District, developing scenario generation algorithm evaluating 400+ viable school closure scenarios with equity-focused indicators.

## August 2023

Awarded Dean's Fellowship to pursue M.S. in Education Data Science at Stanford University Graduate School of Education.

## 2022

Received Rookie Chess Coach of the Year award from DPSCD STEM Activities Department for building the chess program at my school.
