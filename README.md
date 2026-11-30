# Goodreads Redesign

A research-driven UX/UI redesign of the Goodreads website, designed in Adobe XD. The project started with a question I kept running into as a user: **why is such a popular app so hard to navigate?** I tested it with real users, ran a heuristic evaluation, and redesigned the **Home**, **My Books**, **Browse**, **Book Details**, and **Profile** pages around what I found.

[View the interactive prototype](https://xd.adobe.com/view/aebb7cdc-d118-415e-8a75-a4fd615ff038-fbe8/) · [Design brief](docs/Design_Brief.docx) · [Heuristic evaluation](docs/Heuristic_Evaluation.docx) · [XD source file](source/goodreads_redesign.xd)

> This is an independent student project. It is not affiliated with, endorsed by, or sponsored by Goodreads or Amazon. Screenshots of the original site are included only for before-and-after comparison.

![Redesigned Goodreads home page](images/mockups/home.png)

| | |
|---|---|
| **Role** | UX researcher and UI designer (solo project) |
| **Tool** | Adobe XD, with hand-drawn paper wireframes |
| **Focus** | Navigation, feature discoverability, simplifying the interface |
| **Pages redesigned** | Home, My Books, Browse, Book Details, Profile |

---

## The Problem

Goodreads helps people track books they have read or want to read. It has a lot of features, but many users struggle to find them. In the app, the main navigation holds Home, My Books, Browse, and Community, and key tasks like updating progress or creating a shelf are easy to miss.

**Goals**
- Create a clearer navigation bar and system
- Make special features easier to find and use
- Simplify the interface for a better overall experience

**Hypothesis:** Redesigning the UI will give users a better experience and increase engagement across the site and its features.

**Who it's for:** Newer users who have struggled to learn the app. Goodreads serves a broad audience, from parents tracking their kids' reading to adults chasing a yearly goal, so the redesign had to stay approachable for all of them.

---

## Research

I used four methods: a SWOT analysis, a competitive analysis, a heuristic evaluation, and user research (usability testing plus an interview).

### 1. User research

**Method.** I ran usability tests with less experienced users and an interview with a more experienced user to see which features they liked, which they didn't, and how they felt about the navigation.

**Test tasks** (each participant completed the same seven):
1. Use the search bar to find a book
2. Add a book to "Want to Read"
3. Add a book to "Currently Reading"
4. Add a book to "Read"
5. Find shelves
6. Update progress on a book
7. Write a review

**Participants.** Three people with different ages, tech comfort, and reading habits: an inexperienced adult (infrequent reader), an inexperienced teen (frequent reader, great with technology), and an experienced young adult (avid reader).

**What I found**

| Finding | Evidence | Design response |
|---|---|---|
| Users couldn't tell where things were | Participant 1 had trouble knowing where to find features | Clearer nav bar titles and consistent nav icons |
| Changing a book's status was confusing | Participant 1 struggled to move a book from "Want to Read" to "Currently Reading" | Added obvious drop-down indicators |
| Updating progress was hard to find | Participant 1 was confused about how to update progress on the book page | Surfaced "Edit your activity" and progress on the book details page |
| "Add shelf" was easy to overlook | Participant 1 skipped it on My Books | Rebuilt My Books around large, clickable shelves with an obvious **Add** tile |
| The site feels cluttered | Participant 2 called it "annoying" with "lots of words" | Removed extra text and features from Browse, Profile, and Book Details |
| Even experienced users miss features | Participant 3 suggested a "search by quote" feature, which Goodreads already has | Made important features stand out and cut the fluff |
| The home sidebar works | Participants 1 and 2 relied on it | Kept the sidebar on Home |

**The big insight.** The most common phrase across sessions was **"hard to navigate."** Features exist but aren't in intuitive places, and nothing explains how to reach them. The structure wasn't working for new *or* veteran users.

**How might we** re-categorize and simplify the interface for a better user experience?

### 2. Heuristic evaluation

I evaluated version 4.8.1 of the Goodreads app on 8/22/23 against Jakob Nielsen's 10 usability heuristics, rating each problem on a 0 to 4 severity scale. Three problems turned up:

| # | Problem | Heuristic | Severity |
|---|---|---|---|
| 1 | **Update progress disappears.** It's available from the home sidebar, but once you open the book's details page, there's no way to edit your page progress. | User control and freedom | 2 |
| 2 | **Unpublished books can be marked "read" and reviewed.** One unreleased book with no cover, plot, or release date already had 774 ratings, which skews the numbers. | Error prevention | 1 |
| 3 | **Progress comments vanish.** Notes you add while reading aren't visible when you write your final review, so you have to dig through reading activity and copy them over. | Recognition rather than recall | 2 |

| Progress editable on Home | Gone on the book page | Unpublished book with ratings |
|---|---|---|
| ![](images/research/heuristic-update-progress-home.png) | ![](images/research/heuristic-book-details-no-progress.png) | ![](images/research/heuristic-unpublished-book.png) |

None of the issues were severe, but fixing them would make the experience noticeably smoother. Full write-up: [Heuristic evaluation](docs/Heuristic_Evaluation.docx).

### 3. SWOT analysis

| Strengths | Weaknesses |
|---|---|
| Generally aesthetically pleasing | Unreliable search engine |
| Sidebar of current reads on the home page (website only) | Multiple steps required for simple tasks |
| Lots of diverse, current content | Inconsistencies in layout |
| Backed by Amazon | |

| Opportunities | Threats |
|---|---|
| A help line of some kind | Trolls and fake ratings |
| Connecting to libraries | Amazon sharing user reviews on Amazon shopping |
| Better organization and accessibility of tools | |

### 4. Competitive analysis

Goodreads has no competitor with its popularity or resources, but trends like #BookTok mean more book-tracking sites are coming. An easy, intuitive UI is essential to staying ahead. I looked at StoryGraph, Bookly, and Bookworm Reads.

| StoryGraph | Bookly | Bookworm Reads |
|---|---|---|
| ![StoryGraph](images/research/competitor-storygraph.png) | ![Bookly](images/research/competitor-bookly.png) | ![Bookworm Reads](images/research/competitor-bookworm-reads.png) |

### Personas

| | |
|---|---|
| ![Isabel and Kennedy](images/research/persona-isabel-kennedy.png) | ![Robbie and Richard](images/research/persona-robbie-richard.png) |

Four personas covered a spread of ages and goals: a high school student who wants to read more, a stay-at-home parent tracking books she reads with her daughter, an ER resident connecting with his girlfriend over books, and a retired salesman looking for non-fiction recommendations for his book club.

---

## Design Process

### Wireframes

I started with hand-drawn wireframes for each main page, plus a sketch for circular navigation buttons (notifications, messages, friends, profile).

| Home | My Books | Browse |
|---|---|---|
| ![Home wireframe](images/wireframes/home.png) | ![My Books wireframe](images/wireframes/my-books.png) | ![Browse wireframe](images/wireframes/browse.png) |

| Community | Nav icons | Book details and update progress |
|---|---|---|
| ![Community wireframe](images/wireframes/community.png) | ![Nav icon sketch](images/wireframes/nav-icons.png) | ![Book details wireframe](images/wireframes/book-details.png) |

### UI style guide

![Color palette](images/design/color-palette.png)

| Color | Hex |
|---|---|
| Off-white | `#F8F7F3` |
| Green | `#419C69` |
| Dark brown | `#342C21` |
| Gold | `#F2C063` |
| Warm gray | `#E1DBD5` |

**Typography:** Encode Sans and Merriweather.

| Encode Sans | Merriweather |
|---|---|
| ![Encode Sans](images/design/type-encode-sans.png) | ![Merriweather](images/design/type-merriweather.png) |

---

## The Redesign

Screens below are exported from the XD file. The **My Books**, **Browse**, and **Profile** pages saw the biggest changes.

### Home
Kept the sidebar that users liked (current reads and the reading challenge) and cleaned up the updates feed.

| Original | Redesign |
|---|---|
| ![Original home](images/original/home.png) | ![Redesigned home](images/mockups/home.png) |

### My Books
The original page crammed a sidebar of shelves and a dense grid of covers together. I removed the sidebar and made each shelf a large, clickable card showing its books, with an obvious **Add** tile for creating a new shelf. This directly addresses the participant who overlooked "add shelf."

| Original | Redesign |
|---|---|
| ![Original My Books](images/original/my-books.png) | ![Redesigned My Books](images/mockups/my-books.png) |

Opening a shelf shows its books at a glance:

| Currently Reading | Read |
|---|---|
| ![Currently Reading shelf](images/mockups/my-books-currently-reading.png) | ![Read shelf](images/mockups/my-books-read.png) |

### Book Details
Kept the most-liked parts of the page (details and buying options) and removed the extra text that made it feel overwhelming. The status drop-down now has a clear arrow, and **Edit your activity** with progress sits right under the cover.

![Redesigned book details](images/mockups/book-details.png)

### Browse
Simplified into clean rows of recommendations and trending books, each with a clear "Want to Read" button.

| Browse | Recommendations |
|---|---|
| ![Browse](images/mockups/browse.png) | ![Browse recommendations](images/mockups/browse-recommendations.png) |

### Profile
Profile info, reading challenge, friends, and groups on one calm page.

![Redesigned profile](images/mockups/profile.png)

---

## Testing Results

Users liked the changes to **My Books** and the shelves. They found the first page with clickable shelves cleaner and easier to navigate. I focused on removing the extra text and features that confused people, and applied the same approach to Browse and Profile.

This is still a first round of testing with a small group, so these are early signals, not proof. Continued testing is needed to make sure the site keeps getting *more* user friendly.

## Next Steps

- Build out the remaining pages: notifications, discussions, inbox, review page
- Refine the nav bar with consistent font size and spacing
- Examine whether a separate Community page is needed, or whether its features fit better elsewhere
- Add functionality: search, "Want to Read" drop-downs, comments, and posting options
- Fix the issues from the heuristic evaluation (progress on the book page, blocking reviews of unpublished books, and keeping progress notes visible when writing a review)
- Run continuous user testing

## What I Learned

- **Small edits make big differences.** Almost nothing ended up how I first pictured it.
- **It's easy to slip into recreating a site instead of redesigning it.** Staying anchored to the research kept me honest.
- **Less is more.** Even as a self-proclaimed maximalist, I found that features that seem necessary can overwhelm a page.
- I got hands-on practice with Adobe XD, from wireframes to a clickable prototype.

---

## Repository Contents

```
GoodreadsRedesign/
├── README.md
├── source/
│   └── goodreads_redesign.xd    # Adobe XD source file
├── docs/
│   ├── Design_Brief.docx        # Full research and design write-up
│   └── Heuristic_Evaluation.docx
└── images/
    ├── research/                # Competitors, personas, heuristic screenshots
    ├── wireframes/              # Hand-drawn wireframes
    ├── design/                  # Palette and type specimens
    ├── mockups/                 # Final XD screens
    └── original/                # Original Goodreads screens for comparison
```

To explore the design, open `source/goodreads_redesign.xd` in Adobe XD, or view the hosted prototype linked at the top (Adobe XD is no longer in active development, so the hosted link may stop working, which is why the source file is included).

## Author

**Lillia Stidam**
[GitHub](https://github.com/lstidam)