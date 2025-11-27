# Bluesky Posts Scraper
This project collects public post data from the Bluesky platform, giving you a straightforward way to analyze conversations, trends, and user activity. It focuses on clean, structured extraction so you can plug the results into any workflow with minimal effort. If you need reliable Bluesky post scraping for research, monitoring, or analytics, this tool has you covered.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Bluesky Posts Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The scraper collects detailed information from public posts and returns it in an organized dataset. It solves the challenge of manually gathering Bluesky content at scale and is ideal for analysts, developers, and teams tracking platform activity.

### Why This Matters
- Helps you analyze user interactions and engagement patterns.
- Supports monitoring specific topics, hashtags, or users.
- Offers structured, machine-friendly results for automation.
- Reduces time spent manually searching and collecting data.
- Works well for both one-off pulls and recurring research tasks.

## Features
| Feature | Description |
|---------|-------------|
| Query-based scraping | Pull posts using specific search terms, hashtags, or user queries. |
| Time-range filtering | Limit results using `since` and `until` parameters for historical research. |
| Language targeting | Extract only posts written in your preferred languages. |
| Engagement metrics | Fetch likes, replies, and repost counts for analysis. |
| Media extraction | Capture thumbnails, full images, and attachments. |
| Flexible sorting | Choose between latest or top-ranked posts. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique identifier for each post. |
| authorId | User ID of the post creator. |
| authorName | Display name of the author. |
| authorUsername | Username/handle associated with the user. |
| authorAvatar | URL to the author’s avatar image. |
| text | The full text of the post. |
| images | Array of image objects with URLs and metadata. |
| primaryImage | Full-size primary image when available. |
| link | Any attached external link. |
| createdAt | Timestamp of when the post was published. |
| langs | Languages detected in the post. |
| replyCount | Number of replies. |
| repostCount | Number of reposts. |
| likeCount | Number of likes. |
| url | Direct link to the post on Bluesky. |

---

## Example Output

    [
      {
        "id": "bafyreibqjfx2ejvxkd3okjtodoyqvoyk7wuberwonsakdjv4yahp2lrn4a",
        "authorId": "did:plc:pc2aiklrpzwgsiq3fuohbui4",
        "authorName": "Keri Warbis",
        "authorUsername": "keriwarbis.bsky.social",
        "authorAvatar": "https://cdn.bsky.app/img/avatar/plain/did:plc:pc2aiklrpzwgsiq3fuohbui4/bafkreihgejbtckxrsgrba7ckx6mlsofe6nzvs4t2m54y2in6edcp65tlne@jpeg",
        "text": "Bit sunburnt from yesterday’s stint in the garden.\n\nBit hungover from Eurovision.\n\nAnother day of sun and entertaining ahead.\n\nSunday roast at The Grand will be happening to round of the day.",
        "images": [
          {
            "thumb": "https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:pc2aiklrpzwgsiq3fuohbui4/bafkreiejc6jc4z47urksbwn7owoyyi4o46ufi362e52bscl4bsjrj4izyq@jpeg",
            "fullsize": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:pc2aiklrpzwgsiq3fuohbui4/bafkreiejc6jc4z47urksbwn7owoyyi4o46ufi362e52bscl4bsjrj4izyq@jpeg",
            "alt": "",
            "aspectRatio": {
              "height": 820,
              "width": 828
            }
          }
        ],
        "link": null,
        "primaryImage": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:pc2aiklrpzwgsiq3fuohbui4/bafkreiejc6jc4z47urksbwn7owoyyi4o46ufi362e52bscl4bsjrj4izyq@jpeg",
        "createdAt": "2024-05-12T08:36:29.345Z",
        "langs": ["en"],
        "replyCount": 0,
        "repostCount": 0,
        "likeCount": 0,
        "url": "https://bsky.app/profile/keriwarbis.bsky.social/post/3kxkwdhu77o23"
      }
    ]

---

## Directory Structure Tree

    Bluesky Posts Scraper/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── bluesky_parser.js
    │   │   └── utils_time.js
    │   ├── outputs/
    │   │   └── exporters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── queries.sample.txt
    │   └── sample-output.json
    ├── package.json
    └── README.md

---

## Use Cases
- Researchers track topic trends to understand how discussions evolve over time, helping them identify emerging patterns.
- Marketing teams follow influencers or brand mentions to refine campaigns and messaging.
- Analysts monitor user engagement on specific themes so they can assess audience reactions.
- Developers integrate Bluesky post data into dashboards to power real-time insights.
- Journalists keep an eye on public conversations to support data-driven reporting.

---

## FAQs
**How do I limit the number of posts returned?**
Use the `limit` parameter to cap the number of posts per query.

**Can I filter posts by language?**
Yes, setting the `language` option restricts results to posts in specific languages.

**Does it support date-range filtering?**
You can use `since` and `until` fields to control the time window for extraction.

**What formats can I export the data to?**
Results can be converted into JSON, CSV, or any format supported by your processing pipeline.

---

### Performance Benchmarks and Results

**Primary Metric:** Consistently processes around several hundred posts per minute depending on query complexity and network conditions.

**Reliability Metric:** Maintains a high completion rate with stable extraction across varying content types.

**Efficiency Metric:** Handles large batches with minimal overhead, allowing scalable automation.

**Quality Metric:** Extracted data reaches a strong completeness level with detailed metadata, accurate timestamps, and well-structured media fields.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
