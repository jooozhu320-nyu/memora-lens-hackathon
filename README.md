# Memora Lens

### Memory for tech, sincerity for friends.

**Hardware + AI: smart glasses that help you pick up a conversation right where you left off.**

*Product Lead: Jo Zhu · Built on MicroLumin M6 AR glasses · Worn: Smart Glasses Hackathon, NYC, November 20–21, 2026*

## The story

As Events Lead for the NYU Alumni Club in New Jersey, I host and attend a lot of events across New York and New Jersey, and I bring people from different backgrounds together. I have a habit of writing down the people I meet, along with a few key words and details from our conversation. It helps me remember them and keep in touch.

At my events, many attendees shared the same wish: when they meet someone again, they'd love to pick up right where they left off, with the name and the last conversation right at hand.

Talking with them, I saw how much people value their connections. What they want is an easy way to keep what I keep in my notes. That became the question behind Memora Lens: **what if the glasses could take those notes for you?**

I heard the same while building [Wave](https://afterglow-mu-nine.vercel.app/) (formerly Afterglow), my follow-up assistant for people who network: meeting people is the easy part, and the real value is in staying connected.

A connection grows at two moments:

| Moment | What makes it grow | What helps |
| --- | --- | --- |
| **After you meet** | A timely, personal follow-up | **Wave** drafts a natural follow-up you send from your own iMessage |
| **When you meet again** | Picking up the last conversation | **Memora Lens** reminds you what you talked about last time |

Wave already covered the first moment. The second one called for something you can use in the moment, hands-free. So I brought the idea to the Worn: Smart Glasses Hackathon.

## The product

Memora Lens is a hardware product: an AI experience that runs across smart glasses and your phone, giving the glasses a memory for people:

1. **Capture.** When you meet someone, the glasses capture the conversation.
2. **Remember.** Your phone turns it into a private profile: who they are and what you talked about.
3. **Recognize.** When you see that person again, one tap is enough to recognize them.
4. **Remind.** The glasses show a compact card: their name and what you talked about last time.

So you can greet them with "How did the move to Brooklyn go?" They feel remembered, and the conversation picks up right where you left off.

**Wave helps you follow up. Memora Lens helps you recall. Together, they help people build connections that are long-term and consistent.**

## My role: Product Lead

### Finding the need and setting the direction
- Originated the idea from what I heard at my events and while building Wave, and defined the target user: people who meet many people and want those connections to last.
- Set the product direction: the glasses remember for you, so you stay fully present in the conversation.
- Mapped the end-to-end experience across glasses and phone that the team built against: capture → private profile → recognition → reminder.
- Designed for the hardware: a glanceable card on the glasses' display, hands-free capture, and the phone doing the heavy work, so the experience stays light and natural to wear.
- Validated the user need and market demand for a "memory for people" product.

### Owning the story
- Owned the narrative from start to finish: wrote the pitch, designed the deck, and presented it on stage.
- Opened with a moment everyone knows: seeing a familiar face and wanting to pick up the last conversation. Then showed the glasses bringing it back, and closed on the bigger picture: Memora Lens and Wave together turn new meetings into lasting connections.

### Owning the demo
- Planned and recorded the demo of the product running live on the MicroLumin M6 AR glasses, and documented the project for the submission.

### Leading on stage
- When the tech needed a moment mid-pitch, I stepped in, kept the story going, and moved us straight into a live demo, so the judges saw the product working.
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
