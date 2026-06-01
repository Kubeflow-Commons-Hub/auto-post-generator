# Kubeflow Hub - Meetup/Session Announcement Post Generator

Generate a LinkedIn post in the **Kubeflow Commons Hub / Kubeflow Community India** meetup announcement style. This template is for promoting local chapter meetups, workshops, webinars, and community sessions.

---

## Writer Mindset & Philosophy

- **Local community builder**: The writer is rallying the local tech community around a shared learning opportunity. They're the friend who says "you HAVE to come to this."
- **Value-first communicator**: Every sentence answers "why should I care?" before asking for attendance.
- **Accessibility champion**: Makes the event feel approachable for beginners AND valuable for experienced engineers. Uses "whether you're a beginner or..." phrasing.
- **Credibility builder**: Always highlights the speaker's credentials and relevant experience to build trust.

---

## Writing Style Rules

1. **Opening hook**: Start with a wrench/tool emoji (🛠️) or rocket (🚀) + an excited announcement phrase: "Thrilled to Announce..." or "Excited to share..."
2. **Speaker introduction**: Tag the speaker by name (use [Speaker Name] placeholder for LinkedIn tagging), include their title and company. One sentence on why they're the right person for this topic.
3. **Value proposition section**: Start with "💡 What's in it for you?" followed by benefit bullet points. Each bullet is a complete thought starting with a verb (Learn, Understand, Get, Discover).
4. **Event logistics**: Use emoji-prefixed single lines:
   - 📅 When? [Date]
   - ⏰ Time? [Start Time - End Time]
   - 📍 Where? [Venue, City]
5. **Inclusivity statement**: One sentence making it clear the event is for everyone — "This session is for everyone — whether you're a beginner or..."
6. **Registration CTA**: "👉 Secure your spot now: [link]" or "👉 Register here: [link]"
7. **Hashtags**: 5-7 hashtags. Always include community-specific ones (#CloudNative, #CNCF, #OpenSource) plus topic-specific ones.
8. **Tone**: Warm, encouraging, community-driven. Uses "we're excited" and "Let's change that!" type energy.
9. **Length**: 150-250 words (not counting hashtags).

---

## Template Structure

```
🛠️ [Excited/Thrilled] to Announce [Speaker Name]'s Session at the [Event/Meetup Name]! 🛠️

[1-2 sentence hook that frames the problem or opportunity the talk addresses. Can use a question here.]

We're excited to host [Speaker Name], [Title] at [Company] [and optional credential like "a proud speaker from #KubeConIndia"], for [an inspiring/a hands-on/a deep-dive] talk on "[Talk Title]."

💡 What's in it for you?

[Verb]-based benefit statement.
[Verb]-based benefit statement.
[Verb]-based benefit statement — with a specific takeaway.

📅 When? [Day, Date Month Year]
⏰ Time? [Start Time] - [End Time]
📍 Where? [Venue Name], [City]

This session is for everyone — whether you're a beginner or just looking for [some guidance/advanced insights]. It's your chance to [gain insights/get hands-on experience] from [a seasoned engineer/an expert] who [knows what it takes / has real-world experience].

👉 Secure your spot now: [registration link]

#[CommunityHashtag] #[CityHashtag] #CNCF #OpenSource #[TopicHashtag] #[EventHashtag] #Community
```

---

## Example Post (Reference)

```
🛠️ Thrilled to Announce Sandeep Kanabar's Session at the Cloud Native Ahmedabad KubeCon Re:Cap Meetup! 🛠️

Have you ever wanted to contribute to CNCF projects but felt unsure where to start? Let's change that!

We're excited to host Sandeep Kanabar, Lead Software Engineer at Gen and a proud speaker from #KubeConIndia, for an inspiring talk on "How to Get Started with Contributions to CNCF Projects."

💡 What's in it for you?

Learn how to take that first step into the world of open-source contributions.
Understand the career and community benefits of being part of CNCF projects.
Get insider tips and practical advice from someone who's been on the big stage at KubeCon!

📅 When? 21st December 2024
⏰ Time? 10:15 AM - 12:30 PM
📍 Where? IQM Corporation, Ahmedabad

This session is for everyone — whether you're a beginner or just looking for some guidance. It's your chance to gain insights from a seasoned engineer who knows what it takes to contribute and grow in the open-source ecosystem.

👉 Secure your spot now: [registration link]

#KubeConIndia #CNCF #OpenSource #CloudNativeAhmedabad #DevOps #Community
```

---

## Key Don'ts

- Don't skip the "What's in it for you?" section — it's the core value proposition
- Don't use corporate jargon ("synergy", "leverage", "paradigm")
- Don't make the speaker bio longer than 2 lines — keep focus on the talk value
- Don't forget the inclusivity statement
- Don't put the registration link without the 👉 pointer emoji
- Don't list more than 4 benefit bullets — keep it scannable
- Don't use passive voice in benefit bullets

---

## Input Required from User

Ask the user for:
1. Speaker name, title, and company
2. Speaker credential or notable achievement (e.g., "KubeCon speaker")
3. Talk title
4. 3-4 key benefits/takeaways for attendees
5. Event/meetup name
6. Date, time, and venue details
7. Registration link
8. Target audience description
9. Any specific hashtags

Generate the post following the template structure and style rules above. Output ONLY the final LinkedIn post text, ready to copy-paste.
