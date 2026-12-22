---
title: "Home"
date: 2019-02-20T16:11:19
author: "Fran"
banner_tagline: "To promote, elevate and evolve VFX/CG pipelines"

# The in-person cancellation went out in September and refunds are done, so the hero now
# leads with the online programme. Uncomment to bring back the struck-through line.
# cancelled_event:
#   flag: "Cancelled"
#   what: "In person · BCIT Vancouver · Thursday 17 September 2026"

event_location: "TPC 2026"
# Big amber pills next to the edition label: the first thing people should take away.
event_badges: ["Online", "Free"]
event_address: "Watch the recordings from anywhere"
event_date: "Tuesday 20 & Tuesday 27 October 2026"
event_time: "The Pipeline Awards · Tuesday 15 December 2026"

banner_blurb: "Two days of talks from people who have built production pipelines at Digital Domain, Stability AI, Pixar, Ubisoft, Sony Pictures Imageworks and The Mill, plus the kickoff of the DPPA Online Speaker Series with Alex Hughes of Miris. All three sessions are free to watch on YouTube, and so is the tenth Pipeline Awards show, which closed out the year on 15 December. Next, the DPPA is a GDC Festival of Gaming Community Partner, in San Francisco from 1 to 4 March 2027."

# The hero shows these bullets in place of the blurb (the blurb stays as the meta description).
# Markdown is allowed: lead with a bold phrase so the list scans.
banner_points:
  - "**Two days of talks, free to watch** from people who have built production pipelines at Digital Domain, Stability AI, Pixar, Ubisoft, Sony Pictures Imageworks and The Mill"
  - "**DPPA Online Speaker Series kickoff** with Alex Hughes of Miris, recorded on the afternoon of the 20th"
  - "**The tenth Pipeline Awards** closed out the year on 15 December: congratulations to Jean-Francois Panisset and the Realtime Pipeline on Twisted team at Dwarf Animation Studio. [Watch the show on YouTube](https://youtu.be/e7R1GRbenIg)"

# The next big event, as a callout card in the hero just under the TPC 2026 block.
# It removes itself once end_date has passed. Delete or comment out to hide it sooner.
hero_feature:
  eyebrow: "Next up · GDC Festival of Gaming 2027"
  title: "We're bringing the pipeline community to GDC"
  tile: { top: "Mar", main: "1–4", bottom: "2027" }
  time: "1 – 4 March 2027"
  format: "San Francisco"
  description: "The DPPA is a GDC Community Partner: our Global Pipelines Forum and a community meetup at the Moscone Center, with Beers of a Feather in the works."
  end_date: 2027-03-05
  buttons:
    - text: "What we're planning"
      url: "/#gdc"
      style: "btn-feature"

# GDC Festival of Gaming 2027, as a featured section under the hero (layouts/partials/gdc-feature.html).
# The partnership needs the GDC logo and dates on the site until 4 March 2027 and a month of the
# official banner ad; the section, the hero card above and the navbar link go away after end_date.
gdc_feature:
  end_date: 2027-03-05
  eyebrow: "Next up · GDC Community Partner"
  heading: "We're bringing the pipeline community to GDC"
  intro: "TPC 2026 is a wrap. Next, the DPPA heads to GDC Festival of Gaming in San Francisco as a Community Partner, bringing pipeline developers, technical artists and TDs from games, film and beyond together in person."
  lockup: "/img/gdc/gdc-festival-of-gaming-lockup-white.svg"
  logo: "/img/gdc/gdc-festival-of-gaming-white.svg"
  dates: "1 - 4 March 2027"
  location: "San Francisco"
  items:
    - kicker: "GDC session"
      title: "Global Pipelines Forum"
      meta: "90 minutes · Roundtable · Time to be announced"
      body: "Our signature Global CG Pipelines Birds of a Feather, straight from SIGGRAPH to GDC: pipeline developers, technical artists and technical leads comparing what is working across studios."
    - kicker: "At the Moscone Center"
      title: "Community meetup"
      meta: "Time to be announced"
      body: "Come and learn about the DPPA and our partners, what we do all year round, and how to get involved."
    - kicker: "After hours"
      title: "Beers of a Feather: GDC Edition"
      meta: "Date and venue to be announced"
      body: "Relax, talk shop and network with fellow pipeline TDs, technical artists and tools developers. We're planning it with Turtle Tech Art, and the RSVP will go up on Luma."
  pass:
    text: "Save 10% on a GDC Festival of Gaming pass with our Community Partner code"
    code: "CP-3OeIl"
    button: "Get your pass"
    url: "https://gdconf.com/"
  updates: 'We will post times and RSVP links here, in our <a href="https://newsletter.pipedev.org/forms/nfrm_BzLMaLXv">newsletter</a> and on <a href="https://discord.gg/PU8hygUfbf">Discord</a>.'
  # Official GDC Community Partner web ads, unaltered (728x90, and 300x50 on phones).
  banner:
    url: "https://gdconf.com/"
    desktop: "/img/gdc/gdc27-community-web-ad-728x90.gif"
    mobile: "/img/gdc/gdc27-community-web-ad-300x50.gif"
    alt: "We're bringing our community to GDC. GDC Festival of Gaming, March 1 to 4, 2027, San Francisco."

# The October sessions are over, so the hero buttons link to their YouTube recordings.
banner_buttons:
  - text: "Watch · The Agentic Pipeline"
    url: "https://youtu.be/bWvxBu_vVes"
    style: "btn-accent btn-watch"
  - text: "Watch · Speaker Series kickoff"
    url: "https://youtu.be/FmnC742Ogvw"
    style: "btn-accent btn-watch"
  - text: "Watch · Core Pipeline Services"
    url: "https://youtu.be/u6NRNxPXdTo"
    style: "btn-accent btn-watch"
  - text: "Watch · The Pipeline Awards"
    url: "https://youtu.be/e7R1GRbenIg"
    style: "btn-accent btn-watch"

# The line-up as a row of faces under the hero buttons. Ids are in data/tpc2026_speakers.yaml.
hero_speakers:
  ids: ["hanno-basse", "bert-van-brande", "fermi-perumal", "cyrus-rahgoshay", "alex-hughes", "dan-englesson", "alan-mcseveney", "cole-pearsall"]
  caption: 'Eight speakers across 20 & 27 October · <a href="#events">Meet them</a>'

# Switched off: the cancellation is no longer news. Set show: true to bring the banner back.
status_notice:
  show: false
  flag: "Change of plan"
  title: "The in-person conference on Thursday 17 September 2026 has been cancelled."
  body: 'The Pipeline Conference will not take place at BCIT in Vancouver as planned. Rather than lose a year of programme work, TPC 2026 is moving online! Because we are no longer paying for a room in one city, it is free to attend from anywhere. If you bought a ticket you have been refunded in full and automatically. <a href="/2026-event-schedule/">See what is happening instead</a>.'

# The two headliners of Tuesday 20 October, as alternating spotlights under the hero.
spotlights:
  eyebrow: "Tuesday 20 October"
  heading: "Headlining the 20th"
  intro: "A keynote opened the morning, and the DPPA Online Speaker Series kicked off in the afternoon. Both are now on YouTube: watch them together as one day of TPC 2026."
  items:
  - id: "hanno-basse"
    eyebrow: "Keynote · The Agentic Pipeline · 20 October, morning"
    credentials:
      - "Former CTO of Digital Domain, Stability AI, Microsoft Azure Media & Entertainment and 20th Century Fox"
      - "Fellow of SMPTE and member of the Academy of Motion Picture Arts and Sciences"
      - "30 patents"
    heading: "Move control out of the prompt, and back into the pipeline."
    body: "Hanno deconstructs how generative models actually work, exposes their built-in limitations, and shows why they require us to take control back into our own pipelines. For pipeline engineers, TDs and heads of technology grappling with the realities of integrating AI into production, this is the session to watch."
    buttons:
      - text: "Watch the recording"
        url: "https://youtu.be/bWvxBu_vVes"
        style: "btn-accent btn-watch"
      - text: "See the full line-up"
        url: "#events"
        style: "btn-transparent"
  - id: "alex-hughes"
    eyebrow: "Speaker Series kickoff · 20 October, 14:00 Pacific"
    credentials:
      - "Founding engineer at Arch Platform Technologies, bringing VFX and M&E studios into the cloud"
      - "Former Head of Pipeline at Vitality VFX; Digital Domain and Zoic Studios before that"
      - "Creator of SEPT, an open-source file-naming toolkit for VFX"
    heading: "Large Scale Cloud Native Radiance Field Training for Streamable Assets"
    body: "Alex shows how Miris trains radiance fields at cloud scale and turns them into 3D assets that stream to any device: the training infrastructure, the cost model, and the pipeline work in between. The first talk of the DPPA Online Speaker Series, and part of the TPC 2026 programme on the 20th."
    sponsor:
      name: "Miris"
      url: "https://www.miris.com/"
      logo: "/img/miris-logo.svg"
      tagline: "Stream 3D content without limits."
    buttons:
      - text: "Watch the recording"
        url: "https://youtu.be/FmnC742Ogvw"
        style: "btn-accent btn-watch"
      - text: "See the full line-up"
        url: "#events"
        style: "btn-transparent"

online_events:
  eyebrow: "TPC 2026 · Online · Free"
  heading: "Two days of talks and an awards show"
  intro: "We moved TPC 2026 online from Vancouver, and the room got a whole lot bigger. Tuesday 20 October ran morning and afternoon: The Agentic Pipeline, then the kickoff of the DPPA Online Speaker Series with Alex Hughes of Miris. Core Pipeline Services followed on the 27th, and the tenth Pipeline Awards closed out the year on Tuesday 15 December. All three October sessions and the Awards show are free to watch on YouTube: <a href=\"https://www.youtube.com/@ThePipelineConference\" target=\"_blank\" rel=\"noopener noreferrer\">follow the channel</a>, <a href=\"/2026-event-schedule/\">see the full run of show</a>, or <a href=\"https://newsletter.pipedev.org/forms/nfrm_BzLMaLXv\">subscribe to our newsletter</a> for news from TPC."
  items:
    - eyebrow: "Tuesday 20 October · Morning"
      title: "The Agentic Pipeline"
      subtitle: "AI and agentic workflows in digital media pipelines"
      date: "Tuesday 20 October 2026"
      end_date: 2026-10-21
      format: "09:00 – 12:00 Pacific · Online · Recorded"
      speaker_ids:
        - id: "hanno-basse"
          tag: "Keynote"
        - "bert-van-brande"
        - "fermi-perumal"
        - "cyrus-rahgoshay"
      cost: "Free"
      accent: "cyan"
      cta_style: "btn-accent"
      body: "Three talks converging on one argument: generative AI only behaves once the pipeline is holding the reins. Why control cannot live in the prompt; what governance and rights management look like inside a working studio pipeline; and what changes when agents run inside standard 3D software rather than alongside it."
      video_url: "https://youtu.be/bWvxBu_vVes"
    - eyebrow: "Tuesday 20 October · Afternoon"
      title: "Speaker Series Kickoff"
      subtitle: "Large Scale Cloud Native Radiance Field Training for Streamable Assets"
      date: "Tuesday 20 October 2026"
      end_date: 2026-10-21
      format: "14:00 – 15:00 Pacific · Online · Recorded"
      sponsor:
        name: "Miris"
        url: "https://www.miris.com/"
        logo: "/img/miris-logo.svg"
      speaker_ids:
        - "alex-hughes"
      cost: "Free"
      accent: "green"
      body: "Alex Hughes of Miris on training radiance fields at cloud scale and turning them into 3D assets that stream to any device. The training infrastructure, the cost model, and the pipeline work in between. It was the first talk of the DPPA Online Speaker Series, and part of TPC 2026 on the 20th."
      video_url: "https://youtu.be/FmnC742Ogvw"
      cta_style: "btn-accent"
    - eyebrow: "Tuesday 27 October · Morning"
      title: "Core Pipeline Services"
      subtitle: "Pipeline engineering and operations at production scale"
      date: "Tuesday 27 October 2026"
      end_date: 2026-10-28
      format: "09:00 – 12:00 Pacific · Online · Recorded"
      speaker_ids:
        - "cole-pearsall"
        - "dan-englesson"
        - "alan-mcseveney"
      cost: "Free"
      accent: "amber"
      body: "The three layers everything else in a studio sits on: the format, the storage, the automation. Getting to OpenUSD without stalling halfway; taking I/O out of the critical path for rendering, playback and cloud bursting; and handing tedious QC checks to agents on the artist's own workstation, with no proprietary data leaving the building."
      video_url: "https://youtu.be/u6NRNxPXdTo"
    - eyebrow: "Tuesday 15 December"
      title: "The Pipeline Awards Show"
      subtitle: "Closing out the year, live online"
      date: "Tuesday 15 December 2026"
      end_date: 2026-12-16
      format: "09:00 Pacific · Presented live online · Free"
      speakers: "Our 2026 awardees"
      cost: "Free"
      accent: "purple"
      body: "The tenth Pipeline Awards, presented as its own show. Congratulations to Jean-Francois Panisset, Pipeline Hero of the Year, and to the team at Dwarf Animation Studio, whose Realtime Pipeline on Twisted won Pipeline Project of the Year. Thank you to everyone who voted and tuned in. Read more <a href=\"/pipeline-awards/\">about the awards</a>."
      video_url: "https://youtu.be/e7R1GRbenIg"
      video_text: "Watch the show"
      cta_text: "Register free on Luma"
      cta_url: "https://luma.com/hvrcu94q"
      cta_style: "btn-accent"

# Who TPC is for, and the case for two mornings off (Michael Herrera's feedback, Oct 2026).
the_case:
  eyebrow: "Who it's for"
  heading: "Two deeply rewarding mornings of Pipeline content, now on YouTube"
  intro: "TPC is for the people who build and run production pipelines: pipeline engineers and developers, technical directors and technical artists, and the R&D, infrastructure and production technology teams behind animation, VFX, games and real-time media. Students and people new to the industry are just as welcome. This is where you meet the people doing the work."
  image: "/uploads/2026/07/siggraph/pipeline-bof-2026-room.webp"
  image_alt: "A full room of pipeline professionals at one of the DPPA's Birds of a Feather sessions at SIGGRAPH 2026."
  image_caption: "A full house at one of our pipeline Birds of a Feather sessions, SIGGRAPH 2026."
  panel_heading: "Making the case to your manager"
  points:
    - title: "No travel, no ticket"
      body: "Two three-hour mornings and an afternoon talk, free to watch whenever suits you. The only cost is your time."
    - title: "Ideas you can use on Monday"
      body: "How to keep generative models under pipeline control, a staged roadmap to OpenUSD, radiance fields trained at cloud scale and streamed to any device, taking storage I/O off the critical path, and agentic QC that never sends studio data off the workstation."
    - title: "Direct access to thought leaders in the industry"
      body: "Every talk ended in live Q&A with speakers who built pipelines at Digital Domain, Stability AI, Pixar, Ubisoft, Sony Pictures Imageworks, The Mill and Miris."
    - title: "It reaches the whole team"
      body: "The recordings are on the TPC YouTube channel, and the discussion carries on in our <a href=\"https://discord.gg/PU8hygUfbf\">Discord</a>, so what you learn travels back to your studio."
  buttons:
    - text: "Watch · The Agentic Pipeline"
      url: "https://youtu.be/bWvxBu_vVes"
      style: "btn-accent btn-watch"
    - text: "Watch · Speaker Series kickoff"
      url: "https://youtu.be/FmnC742Ogvw"
      style: "btn-accent btn-watch"
    - text: "Watch · Core Pipeline Services"
      url: "https://youtu.be/u6NRNxPXdTo"
      style: "btn-accent btn-watch"

why_attend:
  heading: "Why come along"
  reasons:
    - title: "Engage with professionals in the industry"
      body: "TPC is by engineers for engineers! The board, organisers and volunteers all work in pipeline engineering themselves, and our community spans pipeline developers, technical directors, R&D and infrastructure people from more than 50 studios across 40-plus countries. Online, the hallway track lives on our Discord, and the speakers stay on after their talks."
      image: "/uploads/2026/07/siggraph/beers-of-a-feather-2026.webp"
      alt: "Pipeline engineers talking shop around a laptop at Beers of a Feather, the DPPA's SIGGRAPH 2026 meetup."
      fit: "cover"
      link_text: "Join the Discord"
      link_url: "https://discord.gg/PU8hygUfbf"
    - title: "Learn about the latest cutting edge techniques"
      body: "This year: a former CTO of Digital Domain and Stability AI on why control cannot live in the prompt; Ubisoft's agentic asset production; one of the team who moved Pixar onto OpenUSD; storage lessons from The Mill and Preymaker; and, kicking off our Speaker Series, Miris on radiance fields that stream to any device. Active projects with real budgets and real deadlines, including the parts that broke."
      image: "/uploads/2026/07/siggraph/pipeline-bof-2026-talk.webp"
      alt: "A packed room at one of the pipeline Birds of a Feather sessions the DPPA coordinated at SIGGRAPH 2026."
      fit: "cover"
      link_text: "See the schedule"
      link_url: "/2026-event-schedule/"
    - title: "Celebrate the latest advances with the Pipeline Awards"
      body: "The tenth Pipeline Awards closed out the year on Tuesday 15 December, and the show is now free to watch on our YouTube channel. Our independent panel chose this year's awardees across two categories: Pipeline Project of the Year, for the tools that save studios months of work, and Pipeline Hero of the Year, for the people who build them."
      image: "/uploads/2026/07/TPC2026-awards-scaled.png"
      alt: "The Pipeline Awards title card over a night-time photograph of the Vancouver skyline."
      fit: "contain"
      link_text: "About the awards"
      link_url: "/pipeline-awards/"
---

The Pipeline Conference is the flagship event of the [Digital Production Pipeline Association](https://pipedev.org), a community that spans more than 50 studios and 40 countries across animation, VFX, games and immersive media. It keeps going year-round through our online speaker series, technical roundtables, [Discord](https://discord.gg/PU8hygUfbf) and the pipeline sessions we coordinate at SIGGRAPH and GDC.
