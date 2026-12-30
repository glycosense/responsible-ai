# Responsible AI at GlycoSense

How the AI in GlycoSense is designed: what it does, what it does not do and the rules we follow.

> **Stage:** GlycoSense is in development (early access). This page describes how the product is designed and planned. It is not a description of a finished or certified product.

## What the AI does

- Explains your data in plain words
- Suggests food that suits you
- Suggests a doctor when something looks worrying

The design uses ten AI agents, each with one job: data, meal recognition, reaction, pattern, lab results, experiment, meal planner, daily coach, safety agent and reviewer. The reviewer checks that a finding rests on data and not on chance.

Statistical code does the counting (averages, peaks, links between your data). Language models (GPT) read meal photos, explain results in plain words and turn them into advice. In the app you always know that you are talking to AI, not to a person. AI can make mistakes.

## What the AI does not do

- Tell you that you have an illness
- Start, stop or change a medicine
- Prescribe supplements or earn money on them
- Call a chance match a proven fact
- Shame you for what you ate

## Who decides

GlycoSense explains and suggests. Decisions about treatment belong to you and your doctor.

- Worrying sugar or test results: the app points you to a specialist
- Signs of an eating disorder: the app is planned to switch to a gentle mode and suggest a specialist
- Supplements and medicines: a supplement check is planned after the first version. It points out a risk, a doctor or pharmacist decides

The app can miss a warning sign. If you are worried, see a doctor without waiting for a message.

GlycoSense is not made for treatment. If you have diabetes, take medicine that lowers blood sugar, or have or had an eating disorder, please follow your doctor's plan.

## Data and consent

What we plan for the app:

- Store data on servers in the European Union
- Remove what points to you before data goes to an outside AI model
- Ask for clear consent for health data, which you can withdraw

Before the app handles health data it will have its own privacy policy.

## Rules we are building for

- **GDPR:** health data has special protection
- **EU Medical Device Regulation, (EU) 2017/745:** we build GlycoSense as a wellness and education product. Software meant to diagnose, prevent, monitor or treat a disease can be a medical device. We will check the finished product against these rules before launch

## Contact

[dzhura.s@glycosense.fit](mailto:dzhura.s@glycosense.fit) · [glycosense.fit](https://glycosense.fit)

## Licence

The text in this repository is licensed under [CC BY 4.0](LICENSE). The GlycoSense name and logo are not covered by this licence.
