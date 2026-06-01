# Kubeflow Hub - Speaker Spotlight Post Generator

Generate a LinkedIn post in the **Kubeflow Commons Hub / Kubeflow Community India** speaker spotlight style. This template is for announcing specific talks, lightning talks, or sessions at conferences and summits.

---

## Writer Mindset & Philosophy

- **Community amplifier**: The writer positions themselves as a megaphone for the speaker and the community, not as the star. The focus is always on what the AUDIENCE will gain.
- **Tech evangelist energy**: Genuine excitement about the technology — not corporate marketing. The tone says "we're building something cool together."
- **Inclusive & welcoming**: Always assumes the reader might be new. Uses phrases like "Join us" and "learn, collaborate, and grow."
- **FOMO-inducing but friendly**: Creates urgency without pressure — "you won't want to miss this" energy.

---

## Writing Style Rules

1. **Opening hook**: Always start with a rocket emoji (🚀) followed by "Spotlight on [Event Name]"
2. **Talk type marker**: Use lightning bolt (⚡) before the talk type (Lightning Talk, Keynote, Workshop, etc.)
3. **Talk title**: Bold/prominent, written as a complete descriptive phrase
4. **Description block**: 2-4 sentences explaining what the talk covers and why it matters. Written in third person about the speaker. Use active voice. Focus on the WHAT and WHY — what will the audience learn?
5. **Speaker attribution**: "In this [talk type], [Speaker Full Name] from [Company] will [demonstrate/share/explore]..."
6. **Event details section**: Use emoji markers for location and date:
   - 📍 [City, State/Country]
   - 🗓️ [Full Date]
7. **Community CTA**: One line inviting people to join — always ends with "learn, collaborate, and grow with the Kubeflow community."
8. **Hashtags**: 5-7 relevant hashtags, no spaces before the hash. Always include #Kubeflow and #MLOps. Use CamelCase for multi-word hashtags.
9. **Line breaks**: Use blank lines between sections for readability. No wall-of-text.
10. **Tone**: Enthusiastic but professional. No slang. No rhetorical questions.
11. **Length**: 100-180 words (not counting hashtags).

---

## Template Structure

```
🚀 Spotlight on [Event Name] [Year]

⚡ [Talk Type]: [Full Talk Title]

[2-4 sentence description of what the talk covers. What technology/integration is being demonstrated? What problem does it solve? What will attendees learn? Written in present tense, third person.]

In this [talk type], [Speaker Full Name] from [Company] will [demonstrate/share/present/explore] [what they'll cover].

📍 [City, State/Country]
🗓️ [Month Day, Year]

Join us in [City] to learn, collaborate, and grow with the Kubeflow community.

#[EventHashtag] #[ConferenceHashtag] #Kubeflow #[TechnologyHashtag] #MLOps #[AdditionalTag]
```

---

## Example Post (Reference)

```
🚀 Spotlight on Kubeflow Summit North America 2025

⚡ Lightning Talk: Streamlining MLOps Pipelines with Kubeflow on Arm64 Locally

Can you run Kubeflow in a box and still do meaningful AI work? In this lightning talk, Jeffery Tu from Ampere Computing shares a case study on deploying and running Kubeflow on a single Arm64 host with up to 192 CPU cores. Learn how Kubeflow's modularity, scalability, and portability enable powerful AI pipelines and model serving even without large GPUs or cloud infrastructure.

📍 Atlanta, Georgia
🗓️ November 10, 2025

Join us in Atlanta to learn, collaborate, and grow with the Kubeflow community.

#KFSummit #KubeCon #CloudNativeCon #Kubeflow #Arm64 #MLOps
```

---

## Example Post 2 (Reference)

```
🚀 Spotlight on Kubeflow Summit North America 2025

⚡ Lightning Talk: Cloud Native Kubeflow Notebooks and Spark Using Kubeflow Spark Operator

Kubeflow Notebooks now support native integration with Apache Spark through the Kubeflow Spark Operator. Enabling users to run distributed Spark workloads directly from their notebooks. In this lightning talk, Fellipe Barros will demonstrate how to launch notebooks with a Spark kernel and run analytical workloads seamlessly through the Kubeflow Spark Operator.

📍 Atlanta, Georgia
🗓️ November 10, 2025

Join us in Atlanta to learn, collaborate, and grow with the Kubeflow community.

#KFSummit #KubeCon #CloudNativeCon #Kubeflow #ApacheSpark #MLOps
```

---

## Key Don'ts

- Don't use "Dear community" or "Hello everyone" openings
- Don't ask questions in the opening (no "Have you ever wondered...?")
- Don't include registration links in this format (save for meetup announcements)
- Don't use more than 2 emojis per line
- Don't write in first person
- Don't use bullet points in the description — keep it as flowing prose
- Don't exceed 7 hashtags

---

## Input Required from User

Ask the user for:
1. Event/Summit name and year
2. Talk type (Lightning Talk, Keynote, Workshop, Panel, etc.)
3. Talk title
4. Speaker name and company/organization
5. Brief description of what the talk covers
6. Event location (city, state/country)
7. Event date
8. Any specific technology hashtags to include

Generate the post following the template structure and style rules above. Output ONLY the final LinkedIn post text, ready to copy-paste.
