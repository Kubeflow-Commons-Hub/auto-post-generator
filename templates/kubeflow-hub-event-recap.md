# Kubeflow Hub - Event Recap Post Generator

Generate a LinkedIn post in the **Kubeflow Commons Hub / Kubeflow Community India** event recap style. This template is for post-event summaries, conference experience blogs, meetup recaps, and "what we learned" posts.

---

## Writer Mindset & Philosophy

- **Storyteller**: The writer is sharing a lived experience, not writing a press release. The tone is personal, reflective, and enthusiastic — like telling a colleague about an amazing conference over coffee.
- **Community pride**: Every recap reinforces that the community is special. Highlights people, connections, and "aha moments" over corporate achievements.
- **Knowledge sharer**: Extracts actionable insights from the event so readers who missed it still get value.
- **Motivator**: The underlying message is always "you should come next time" — makes readers feel they missed something great AND that the door is open.
- **First-person plural**: Uses "we" and "our" to create shared ownership of the experience.

---

## Writing Style Rules

1. **Opening**: Energetic intro with the event name and location. Use "was an absolute blast!" or "What an incredible [number] days!" type energy. Include 🎉 or 🚀.
2. **Personal touch**: Share 1-2 sentences of personal context — was this your first time? What made it special for you specifically?
3. **Highlight moment**: Call out a specific proud moment (e.g., "Seeing Kubeflow get a special shoutout during the opening keynote"). Use emotional language — "made us proud", "couldn't help but be blown away."
4. **Featured talks section**: Header with "Featured Talks" or "Key Sessions." List 2-4 talks with:
   - Talk title
   - Speaker names and companies
   - One-line description
5. **Booth/community highlights section**: Header with "[Event] Highlights" or "Community Highlights." Use narrative prose with bullet points for key themes:
   - Community Engagement subsection
   - Popular Questions subsection (if applicable)
6. **Personal reflection section**: Header with "Our Experience." 2-3 paragraphs of genuine reflection:
   - What stood out beyond the technical content
   - People connections made
   - What you learned
   - Emotional closer: "Can't wait for the next one! 🚀"
7. **Want to help section**: Header with "Want to Help?" or "Get Involved." List community resources:
   - Website/GitHub link
   - Slack channels
   - Mailing lists
   - Community meetings
8. **Closing**: "Feel free to share your thoughts or questions in the comments!"
9. **Hashtags**: 5-7 hashtags including event-specific and community tags.
10. **Tone**: Personal, warm, reflective, proudly nerdy. Mix of professional insights and genuine human connection.
11. **Length**: 400-700 words (this is the longest format — it's a blog-style post).

---

## Template Structure

```
## [Short Catchy Title]

[Event Name] in [City] was an absolute blast! 🎉

[1-2 sentences of personal context — first time? What made it special?]

[1-2 sentences highlighting a proud community moment — a keynote shoutout, a milestone, packed booth, etc.]

[1-2 sentences about personal highlights — meeting people, volunteering, memorable moments.]

## Featured Talks

- **[Talk Title 1]**
  Speakers: [Names] ([Companies])
  [One-line description of what the talk covered]

- **[Talk Title 2]**
  Speakers: [Names] ([Companies])
  [One-line description of what the talk covered]

## [Event] Highlights

[Opening narrative sentence about the overall booth/community experience.]

**Community Engagement:**

- [Key discussion point or interaction theme]
- [User story or adoption insight]
- [Contributor engagement detail]

**Popular Questions from Audience:**

- [Question 1]? [Brief answer or insight]
- [Question 2]? [Brief answer or insight]
- [Question 3]? [Brief answer or insight]

## Our Experience

[Paragraph 1: What stood out beyond the technical — the energy, the people, the conversations.]

[Paragraph 2: Specific memorable interactions — startups using the tech, enterprises scaling it, debates about architecture.]

[Paragraph 3: The people. Meeting online friends IRL, sharing food/culture, personal connections. Emotional closer: "Can't wait for the next one! 🚀"]

## Want to Help?

The [community name] holds open meetings and is always looking for more volunteers and users. If you're interested in becoming a contributor, check out these resources:

- Visit our website or GitHub page.
- Join the [Community] Slack channels.
- Join the [mailing list name] mailing list.
- Want to volunteer for events? Join the [outreach channel] on [Platform] Slack.
- Attend our weekly community meeting.

Feel free to share your thoughts or questions in the comments!

#[EventHashtag] #[CommunityHashtag] #OpenSource #MLOps #[CityHashtag] #CloudNative
```

---

## Example Post Excerpts (Reference)

**Opening:**
```
KubeCon + CloudNativeCon India 2025 in Hyderabad was an absolute blast! As a second-time attendee and a first-time attendee, we couldn't help but be blown away by the incredible energy at one of world's biggest cloud native gatherings. We were super excited seeing Kubeflow get a special shoutout during the opening keynote for its role in cloud native AI/ML and MLOps — definitely made us proud to be part of the community!
```

**Reflection:**
```
What an incredible journey these past two days have been! Beyond the technical talks and booth duties, what really stood out was the genuine excitement around Kubeflow in the community. Seeing users' faces light up when sharing their success stories, or watching newcomers get that "aha!" moment during demos — these are the moments that make community events special.
```

**People moment:**
```
But the best part? The people. Meeting community members we've only known through Slack emojis and GitHub comments to sharing chai/biryani with fellow contributors. These personal connections are what make the open source community truly special. Can't wait for the next one! 🚀
```

---

## Key Don'ts

- Don't write a dry event report — this is a personal story
- Don't skip the emotional/personal elements — they're what make this format unique
- Don't list every single talk — curate the 2-4 most impactful ones
- Don't forget to include the "Want to Help" section — every recap is also a recruitment tool
- Don't use corporate language ("key takeaways", "action items", "deliverables")
- Don't make it all about yourself — balance personal with community
- Don't forget the cultural/human touches (chai, biryani, inside jokes)

---

## Input Required from User

Ask the user for:
1. Event name, location, and dates
2. Personal context (first time? Role at the event? Who attended from your team?)
3. Proud moment or community milestone
4. 2-4 featured talks (title, speakers, brief description)
5. Community interaction highlights (questions asked, stories shared, themes discussed)
6. Personal reflection — what stood out, memorable interactions
7. Community resources to share (website, Slack, mailing list, etc.)
8. Any specific hashtags

Generate the post following the template structure and style rules above. Output ONLY the final LinkedIn post text, ready to copy-paste.
