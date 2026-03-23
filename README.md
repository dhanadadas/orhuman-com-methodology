Here is the translated and culturally adapted English README, formatted specifically for an English-speaking tech and NLP audience. I ensured terms like "шинглы" and "канцелярит" were adapted to their industry-standard English equivalents ("n-grams/string matching" and "bureaucratese/corporate speak").

-----

# 🔍 Orhuman: Stylometry and AI Text Detection

Updated March 14

[![Status: Active](https://img.shields.io/badge/Status-Active-success.svg)]()
[![Language: RU](https://img.shields.io/badge/Language-Russian-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)]()

**Orhuman** is an open-source research initiative and a working algorithm in the field of text forensics. We study the linguistic, structural, and semantic patterns of Large Language Models (LLMs) to distinguish organic, human-authored text from machine generation.

🔗 **Live Detector:** [orhuman.com](https://orhuman.com)

## 📌 The Problem: "Uniqueness" is Obsolete

In the pre-ChatGPT era, plagiarism checkers relied on exact string matching (n-grams/shingles) against internet databases. Today, a neural network can generate 100% technically unique text in 10 seconds. Formally, it is written from scratch. Practically, it is devoid of authorial intent, lacks texture, and reads like "plastic."

We have transitioned from catching copy-pasters to **determining the true nature of authorship.**

## 🧬 The 4 States of Authorship (The Orhuman Axis)

Our algorithm doesn't just spit out a generic "AI Percentage." It classifies text into four distinct states:

1.  🟢 **Human-Authored:** A distinct voice, irregular rhythm, personal markers, and the presence of "ontological noise" (imperfect, extraneous details stemming from human memory).
2.  🔵 **Editorial Document:** Dry, highly professional text (legal codes, technical docs, Wikipedia). This status requires mandatory verification against primary sources via fact-checking, as AI frequently mimics this formal genre.
3.  🔴 **AI-Generated:** Machine clichés, filler (fluff), structural symmetry, redundant exposition of the obvious, and absolute sterility.
4.  🟡 **Hybrid Text:** A machine-generated framework containing traces of manual editing or spliced patches (seams) of lived human experience (Injection).

## 📖 The Complete Methodology

We believe in transparent detection tools. You can explore the full list of patterns our parser uses in the specification file:

👉 **[Read the Specification (METHODOLOGY.md)](METHODOLOGY.md)**

## 📜 Evolution History (Changelog)

How the algorithm evolved: from simply hunting for structural clichés to understanding the paradox of formal genres and detecting hybrid splicing.

👉 **[View the Changelog (CHANGELOG.md)](CHANGELOG.md)**


## 🤝 Contributing and Blind Spots

Anyone promising 100% accuracy in AI detection is being disingenuous. Language models are evolving, and humans—often constrained by corporate guidelines—frequently write in sterile "bureaucratese," unintentionally mimicking a machine.

This repository is open for discussion. If you have discovered a new generation pattern or want to dissect a False Positive, please open an Issue.

-----

*Orhuman — Finding the human in the loop.*

-----

Would you like me to draft a sample GitHub "Issue" template in English so that users can standardize how they report False Positives or suggest new patterns?
