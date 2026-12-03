# Memora Lens

### Memory for tech, sincerity for friends.

*Product Lead: Jo Zhu · Worn: Smart Glasses Hackathon, NYC, November 20–21, 2026*

## The story

As an NYU alumni event lead, I host and attend a lot of events in New York, and I bring people from different backgrounds together. I have a habit of writing down the people I meet, along with a few key words and details from our conversation, which helps me remember them and keep in touch. But many attendees told me they can't keep track: a few weeks later they run into someone again, they know the face, but they can't recall the name or the conversation. So they start over: "So, what do you do?" Two strangers, again.

I heard the same while building [Wave](https://afterglow-mu-nine.vercel.app/) (formerly Afterglow), my follow-up assistant for people who network. The people I talked to all said it: meeting people is easy, but staying connected is hard. Most meetings stay one-offs. Not because people don't care, but because the connection is never picked up again.

Looking closer, I saw that a connection grows or fades at two moments:

| Moment | What goes wrong | What helps |
| --- | --- | --- |
| **After you meet** | You mean to follow up, but you don't | **Wave** drafts a natural follow-up you send from your own iMessage |
| **When you meet again** | You remember the face, but not the conversation | **Memora Lens** reminds you what you talked about last time |

Wave already handled the first moment. The second one needed something you could use in the moment, without pulling out your phone. So I brought the idea to the Worn: Smart Glasses Hackathon.

## The product

Memora Lens gives smart glasses a memory for people:

1. **Capture.** When you meet someone, the glasses capture the conversation.
2. **Remember.** Your phone turns it into a private profile: who they are and what you talked about.
3. **Recognize.** When you see that person again, one tap is enough to recognize them.
4. **Remind.** The glasses show a compact card: their name and what you talked about last time.

So instead of "Nice to see you again," you ask, "How did the move to Brooklyn go?" They feel remembered. You skip the awkward restart. The conversation picks up right where you left off.

**Wave helps you follow up. Memora Lens helps you recall. Together, they help people build connections that are long-term and consistent, instead of one-time.**

## My role: Product Lead

### Finding the problem and setting the direction
- Originated the idea from the problem I found building Wave, and defined the target user: people who meet many people at events and want those meetings to last.
- Set the product direction: the glasses remember for you, so you stay in the conversation instead of typing notes afterwards.
- Mapped the end-to-end flow the team built against: capture → private profile → recognition → reminder.
- Validated the user need and market demand for a "memory for people" product.

### Owning the story
- Owned the narrative from start to finish: wrote the pitch, designed the deck, and presented it on stage.
- Chose to open with one moment everyone has lived: you recognize a face, but the conversation is gone. Then showed the glasses bringing it back, and closed on the bigger picture: Memora Lens and Wave together turn one-time meetings into lasting connections.

### Owning the demo
- Planned and recorded the demo of the product working on the MicroLumin M6 glasses, and documented the project for the submission.

### Leading under pressure
- In the middle of the pitch, we hit a technical problem. I took over, kept the room with the story, and moved us straight into a live demo, so the judges still saw the product working.
- The judges responded with strong feedback on the product.

## Teamwork

We were a team of four, and every part of Memora Lens depended on the others.

| Name | Role | Contribution |
| --- | --- | --- |
| Jo Zhu | Product Lead | Idea, product direction, user flow, pitch deck, demo recording and presentation |
| Don Yuen | Technical Lead | Wrote the spec and built the backend, phone app and glasses app |
| Morrison Chang | SDK & Hardware | Explored the M6 SDK and set up Developer Mode on the glasses |
| ET | Glasses Engineer | Glasses app development and on-device testing |

I set the direction and the story; Don turned it into a working system; Morrison and ET got it running on real hardware. The live demo on stage was the four of us together.

The source code in this repository was written by Don Yuen and first published in [DonYuen231/MicroLumin_Hackathon](https://github.com/DonYuen231/MicroLumin_Hackathon). See [BUILD.md](BUILD.md) to build and run it, and [LICENSE.md](LICENSE.md) for the license.
