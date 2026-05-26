# SleepSync — AI-Powered Smart Sleep Coach

Final project for the Building AI course

## Summary

SleepSync is a smart bedside device that combines IoT sensors with AI to analyze your sleep patterns, bedroom environment, and daily habits — then gives personalized recommendations to help you fall asleep faster, sleep deeper, and wake up refreshed. Building AI course project.


## Background

Poor sleep is one of the most underestimated health problems of our time. Despite countless sleep-tracking apps and smart watches, most people still wake up tired, struggle to fall asleep, or sleep through the night without ever understanding why.

This project addresses the following problems:

* Existing sleep trackers show data but rarely explain what to do with it
* Bedroom factors (temperature, humidity, light, noise, CO₂) are usually ignored, even though they hugely affect sleep quality
* Generic advice ("sleep 8 hours", "avoid caffeine") does not work for everyone — each body is different
* Sleep apps depend on phones in the bed, which can disrupt sleep itself
* Chronic sleep issues lead to lower productivity, weaker immunity, weight gain, and worse mental health

My personal motivation comes from years of struggling with inconsistent sleep — going to bed at reasonable times but still waking up tired. I tried apps, smart watches, and supplements, but nothing connected the dots between my environment, my habits, and how I actually slept. I want to build the tool I wished I had.


## How is it used?

SleepSync is a small bedside device with built-in sensors (temperature, humidity, light, sound, air quality) plus an optional non-contact radar sensor that measures breathing and movement without anything worn on the body. It pairs with a simple mobile app.

**Typical use:**

* Place the device on your nightstand and connect it to Wi-Fi once
* Go to sleep normally — no wearables, no phone in bed needed
* In the morning, the app shows a sleep score and a clear explanation of what helped or hurt that night
* Over time, the AI learns your personal patterns and gives concrete suggestions (e.g., "your deep sleep drops when the room is above 21 °C — try lowering the thermostat tonight")

**Who uses it and who is affected:**

* **Primary user:** me, and other people with chronic mild sleep issues who want data plus actionable guidance
* **Secondary users:** shift workers, new parents, people recovering from burnout or anxiety
* **Indirectly affected:** partners sharing the bedroom (the device must be non-disruptive and respect their privacy)

The device should work offline as much as possible, store sensitive sleep data locally, and only sync anonymized summaries to the cloud.


## Data sources and AI methods

The project would combine personal sensor data with public research datasets to bootstrap the models:

* **[PhysioNet Sleep Databases](https://physionet.org/about/database/)** — open polysomnography (PSG) recordings used as gold-standard reference for sleep stages
* **[Sleep-EDF Database](https://www.physionet.org/content/sleep-edfx/1.0.0/)** — labeled overnight sleep recordings for training stage-classification models
* **Personal sensor history** — temperature, humidity, light, sound, motion, and breathing data collected by the device itself
* **Optional user input** — caffeine intake, exercise, stress level, screen time before bed (logged via the app)

**AI techniques planned:**

| Technique | Purpose |
| ----------- | ----------- |
| Time-series classification (e.g., LSTM, 1D-CNN) | Detect sleep stages from breathing and movement patterns |
| Anomaly detection | Spot unusual nights (illness, very poor sleep) and flag them |
| Personalized regression models | Predict how each environmental factor affects YOUR sleep specifically |
| Reinforcement learning (longer term) | Learn which suggestions actually improve sleep for this user over time |

A first version could use a simple decision-tree model on hand-crafted features (avg. temperature, noise events, movement count) — fast, explainable, and good enough to start providing useful feedback.


## Challenges

SleepSync is **not** a medical device and will not solve every sleep problem. Important limitations:

* It cannot diagnose serious conditions like sleep apnea, insomnia disorders, or restless leg syndrome — these need a real sleep clinic
* Contactless sensors are less accurate than full polysomnography; sleep stages are estimated, not measured precisely
* Recommendations work only if the user actually follows them
* Bedrooms shared with partners, pets, or kids create noisy data that confuses the model
* Privacy is critical: sleep data is intimate (when you go to bed, when you wake up, who else is in the room) and must be handled with extreme care
* The model will work poorly for the first few weeks until it learns the user's baseline
* Hardware is expensive and not everyone can afford a dedicated bedside device

Any health-related suggestions should always recommend consulting a doctor for serious or persistent issues.


## What next?

The project could grow in several directions:

* **Family mode** — multiple profiles per device, useful for couples or shared rooms
* **Integration with smart home devices** — automatically dim lights, adjust the thermostat, or turn on a fan based on what the model learned
* **Open hardware version** — design around a Raspberry Pi + cheap sensors so others can build it themselves
* **Sleep coaching chatbot** — let users ask "why did I sleep badly last night?" in natural language
* **Anonymous community insights** — aggregated, privacy-preserving data showing how things like temperature or noise affect sleep across thousands of users

To make this real, I would need to learn more about embedded systems and time-series machine learning, find a collaborator with hardware experience, and probably consult a sleep researcher to make sure the science is sound.


## Acknowledgments

* Inspiration from the [Elements of AI](https://www.elementsofai.com/) and [Building AI](https://buildingai.elementsofai.com/) courses by Reaktor Innovations and the University of Helsinki
* [PhysioNet](https://physionet.org/) for openly sharing high-quality biomedical datasets under the PhysioNet Credentialed Health Data License
* [Sleep-EDF Database](https://www.physionet.org/content/sleep-edfx/1.0.0/) by B. Kemp et al. — open polysomnography recordings
* The book "Why We Sleep" by Matthew Walker — for making me care about this topic in the first place
* TensorFlow and PyTorch — open source under Apache 2.0 and BSD licenses
* I do not use any code, images, or data from others without permission, and I always credit the original creators
