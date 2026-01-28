---
title: "Michael Leon Chrzan"
layout: splash
date: 2026-01-26
permalink: /
header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /assets/images/hero shot 2.jpg
excerpt: "Data Scientist bridging education practice, policy, and data science using machine learning and causal inference to improve K–12 education."
quote: "'Wisdom is the principal thing; therefore get wisdom; and with all your getting, get understanding.' - Cicero"

# intro: 
#   - excerpt: "Hi! I am a Data Scientist at the Center for Educational Data Science and Innovation (EDSI) and recent Stanford graduate with over a decade of experience in education. My work leverages machine learning, predictive & causal inference, and natural language processing to tackle pressing challenges in K–12 education, with a focus on AI for equity, school closure modeling, and ethical AI application."

intro: 
  - excerpt: "<p><em>'Wisdom is the principal thing; therefore get wisdom; and with all your getting, get understanding.' - Cicero</em></p><p>Hi! I am a Data Scientist at the Center for Educational Data Science and Innovation (EDSI) and recent Stanford graduate with over a decade of experience in education. My work leverages machine learning, predictive & causal inference, and natural language processing to tackle pressing challenges in K–12 education, with a focus on AI for equity, school closure modeling, and ethical AI application.</p>"

feature_row:
  - image_path: /assets/images/closure.png
    title: "School Closure Research"
    excerpt: "Machine learning models predicting large-scale school closures using 18 years of national U.S. data"
    url: "projects#closures"
    btn_label: "Learn More"
    btn_class: "btn--primary"
  - image_path: /assets/images/race_topic_model.jpg
    title: "Equity in Education"
    excerpt: "NLP and topic modeling analyzing racial differences in community feedback on school policies"
    url: "projects#equity"
    btn_label: "Learn More"
    btn_class: "btn--primary"
  - image_path: /assets/images/pairadigm logo.png
    title: "pairadigm Package"
    excerpt: "Python library for creating high-quality measurement scales from text using LLMs"
    url: "projects#pairadigm"
    btn_label: "Learn More"
    btn_class: "btn--primary"

feature_row_left:
  - image_path: /assets/splash/feat1-1.jpg
    title: "Left aligned placeholder 1"
    excerpt: "Left-aligned image centered with"
    url: "#test-link"
    btn_label: "Read More"
    btn_class: "btn--primary"
feature_row_right:
  - image_path: /assets/splash/feat1-2.jpg
    title: "Placeholder 1"
    excerpt: "Right-aligned image with ``"
    url: "#test-link"
    btn_label: "Read More"
    btn_class: "btn--primary"
feature_row_center:
  - image_path: /assets/splash/feat1-3.jpg
    title: "Placeholder 1"
    excerpt: "Center aligned image"
    url: "#test-link"
    btn_label: "Read More"
    btn_class: "btn--primary"
---

{% if page.quote %}<p class="quote">{{ page.quote }}</p>{% endif %}

{% include feature_row id="intro" type="center" %}

{% include feature_row %}
