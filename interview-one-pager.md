# Interview one-pager

The day before every interview round, build a one-page prep sheet the user can keep open on the call. It is a talking page, not a script: short bullets they can glance at and speak from. One Letter page replaces a morning of digging through the invite, the posting, earlier-round notes, and company tabs.

Build a fresh sheet for each round, including screens and finals. Start from the calendar invite and email thread, the job description, the employer's site and recent news, the user's real resume stories, and — if this is not the first conversation — the notes or transcript of the earlier round. Read those sources first. Do not write from memory.

## What belongs on the page, and why this order

The layout follows the conversation: who and when, what the company is, what they need versus what the user has actually done, a simple picture of the work, stories to tell, questions to ask, anything still open from last time, and a few hard reminders at the bottom.

**Header.** Company, round, role, how the req came in (`{{via_line}}`: agency or direct, plus a req number if there is one), and the start–end time in the user's timezone. `{{invite_note}}` can flag a different zone on the invite and a reminder to join a few minutes early. Source: the invite and the posting.

**Logistics** (left). Format, length, and tool (video, phone, or on-site). Who is in the room: name, title, and the one fact that matters — who ran the last round, who makes the decision, who missed it. The coral avatar (`.av.g`) marks the decision maker only if a prior round or the invite made that clear; otherwise leave both avatars teal and do not guess. `{{cc_line}}` is the recruiter, scheduler, and anyone else on the thread, in muted type. Add or drop people to match the invite. Source: the invite and email, plus prior-round comments about people.

**{{company}} in 3** (right). Three short bullets: what the company actually does, what has recently changed, and how this role sits in that picture (team, product, or a metric an interviewer already named). Source: the company site and news, plus anything said in a prior round. This is orientation, not a briefing book.

**What they need → your match.** A two-column map. The left column is the posting's real requirements, plus anything an interviewer emphasized, in their words. The right column is only matching experience from the user's resume or from what they have already told you. The yellow tag cites the sources, for example "JD + hiring manager in R1". If the posting calls something "a plus" and the user's experience is thin, say so on the right and bridge from the closest real work. Drop a row you cannot support; do not invent a match to fill the grid. Five to seven rows is typical.

**The flow picture.** A four-column diagram of a likely pattern for this kind of work: incoming channels or sources (`{{in_*}}`), the core system (`{{core_*}}`), a middle layer such as integration or process (`{{mid_*}}`), and what sits downstream (`{{out_*}}`). The yellow tag must stay: this is a talking point — a likely pattern, not the company's confirmed design. Under the core, `{{pitch_1}}` and `{{pitch_2}}` are a one-breath pitch. The bars are a reporting or delivery line (`{{bar_left}}`) and the user's part in the work (`{{bar_right}}`). Source: the posting, prior-round technical comments, and ordinary patterns for the domain. If you do not know their real architecture, keep the diagram generic and leave the tag in place. Do not present a guess as their system.

**Stories to tell** (left). Three or four stories, each with a short title, one or two sentences of fact, and a green "→" line that ties it to something this role needs. Every story comes from the user's resume or a prior round. If a result or number is not on the resume, leave it out or mark `[NEEDS: result]`. These are prompts, not answers to memorize.

**Ask {{ask_name}}** (right). Four or five questions for the person across the table, written so they can be asked almost as-is. They should come from a gap in the posting, a comment from a prior round, or a real choice the team has to make — not generic culture prompts, and not technical deep-dives when the interviewer is a recruiter or pre-screener. A strong closer, when it fits, is: "Six months in, what would tell you this hire was the right call?"

**Close the loop from {{prior_round}}.** Only when there was a prior conversation. Two columns of short follow-ups: points to finish, corrections, things the user said they would come back to, and gaps they already admitted (stay honest; do not stretch). If this is the first conversation, omit the card and let the rest of the page breathe.

**Reminders bar.** Two or three things that would be costly to get wrong in the room: where compensation talk goes (the agency, not the employer, when that is the case), a timebox for answers if the slot is short, and any claim they must not make. Bold the short cue inside each `{{warn_*}}` placeholder. Source: the invite length, the recruiter relationship, and gaps the user has already owned.

**Sources.** A single fine-print line listing what you actually used (invite, job description, transcript, company page, news item). If you did not use it, do not cite it.

## The hard line

Invent nothing: no employers, tools, metrics, dates, people, or anecdotes. If a cell needs a fact you do not have, write `[NEEDS: detail]` and ask the user. Never fill a placeholder with a plausible guess.

## Fitting one Letter page

Keep this visual system: the navy header, hairline cards, the need/have map, the four-column flow, numbered stories, numbered questions, the warn bar, and the source line. If the page overflows, tighten wording first, then nudge font size and gaps down a little (about 7.5–8.8pt). Do not drop a section that has real content, and do not shrink past the point the user can read it on a laptop during a call. Dropping "Close the loop" on a first conversation is the right way to gain space.

Fill the HTML template below, replace every `{{placeholder}}`, and render it to a Letter PDF (and a preview image) at 8.5 × 11 inches. Do not add a SAMPLE badge on a real sheet.

```html
<!DOCTYPE html><html><head><meta charset="utf-8">
<style>
@page{size:Letter;margin:0}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:"IBM Plex Sans",sans-serif;font-size:8.8pt;color:#1d2733;line-height:1.3}
.page{width:8.5in;height:11in;padding:.28in .34in .2in;display:flex;flex-direction:column;gap:7px;overflow:hidden}
.hdr{background:#0f3b5f;color:#fff;border-radius:7px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center}
.hdr h1{font-size:14pt;font-weight:700;letter-spacing:.2px}
.hdr .sub{font-size:8.4pt;opacity:.9;margin-top:1px}
.when{text-align:right}
.when .big{white-space:nowrap;font-size:13pt;font-weight:700;color:#ffd166}
.when .sm{font-size:7.6pt;opacity:.9}
.row{display:flex;gap:6px}
.card{border:1px solid #d5dde6;border-radius:7px;padding:5px 8px;background:#fff}
.card h2{font-size:8.8pt;font-weight:700;color:#0f3b5f;text-transform:uppercase;letter-spacing:.5px;display:flex;align-items:center;gap:5px;margin-bottom:4px}
.card h2 svg{width:13px;height:13px;flex:none}
.tag{font-size:6.6pt;font-weight:600;background:#fff3cd;color:#7a5a00;border-radius:3px;padding:0 4px;text-transform:none;letter-spacing:0;margin-left:auto}
ul{list-style:none}
li{position:relative;padding-left:10px;margin-bottom:2.5px}
li::before{content:"";position:absolute;left:1px;top:4.2px;width:4px;height:4px;border-radius:50%;background:#2a9d8f}
b{font-weight:700}
.muted{color:#5b6b7b}
.kv{display:grid;grid-template-columns:42px 1fr;row-gap:3px;column-gap:4px}
.kv .k{font-weight:700;color:#0f3b5f}
.ppl{display:flex;flex-direction:column;gap:3px}
.p{display:flex;gap:5px;align-items:flex-start}
.av{flex:none;min-width:17px;height:17px;padding:0 4px;border-radius:8px;background:#2a9d8f;color:#fff;font-weight:700;font-size:6.8pt;display:flex;align-items:center;justify-content:center}
.av.g{background:#e76f51}
.map{display:grid;grid-template-columns:1fr 14px 1.25fr;row-gap:1.5px;column-gap:4px;align-items:stretch}
.map .need{background:#eef4fa;border-radius:4px;padding:1px 6px;font-weight:500;display:flex;align-items:center}
.map .arr{color:#2a9d8f;font-weight:700;display:flex;align-items:center;justify-content:center;font-size:9pt}
.map .have{background:#edf7f5;border-radius:4px;padding:1px 6px;display:flex;align-items:center}
.map .hd{font-size:6.9pt;font-weight:700;color:#5b6b7b;text-transform:uppercase;letter-spacing:.4px;background:none;padding:0 6px}
.story{display:flex;gap:6px;margin-bottom:3px}
.num{flex:none;width:15px;height:15px;border-radius:4px;background:#0f3b5f;color:#fff;font-weight:700;font-size:7.3pt;display:flex;align-items:center;justify-content:center;margin-top:1px}
.story .t{font-weight:700}
.story .use{color:#2a7a6f;font-size:7.3pt}
ol.q{list-style:none;counter-reset:q}
ol.q li{counter-increment:q;padding-left:15px;margin-bottom:3.5px}
ol.q li::before{content:counter(q);background:#e76f51;color:#fff;width:11px;height:11px;border-radius:50%;font-size:6.5pt;font-weight:700;display:flex;align-items:center;justify-content:center;top:1px;left:0}
.fu{display:grid;grid-template-columns:1fr 1fr;column-gap:12px}
.warn{background:#fff4f1;border:1px solid #f3c4b5;border-radius:7px;padding:4px 8px;display:flex;gap:10px;align-items:center;font-size:7.4pt}
.warn b{color:#b4452a}
.src{font-size:5.9pt;color:#7a8896;line-height:1.25}
</style></head><body><div class="page">

<div class="hdr">
  <div>
    <h1>{{company}} · {{round}}</h1>
    <div class="sub">{{role}} · {{via_line}}</div>
  </div>
  <div class="when">
    <div class="big">{{when}}</div>
    <div class="sm">{{invite_note}}</div>
  </div>
</div>

<div class="row">
  <div class="card" style="flex: 0 0 41%;">
    <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M8 3v4M16 3v4"/></svg>Logistics</h2>
    <div class="kv">
      <div class="k">Format</div><div>{{format}}</div>
      <div class="k">Who</div>
      <div class="ppl">
        <div class="p"><div class="av g">{{initials_1}}</div><div><b>{{name_1}}</b>, {{title_1}}. {{note_1}}</div></div>
        <div class="p"><div class="av">{{initials_2}}</div><div><b>{{name_2}}</b>, {{title_2}}. {{note_2}}</div></div>
      </div>
      <div class="k">CC'd</div><div class="muted">{{cc_line}}</div>
    </div>
  </div>
  <div class="card" style="flex: 1;">
    <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><path d="M3 21h18M5 21V8l7-5 7 5v13M9 21v-6h6v6"/></svg>{{company}} in 3</h2>
    <ul>
      <li><b>What they do:</b> {{company_what}}</li>
      <li><b>Recent:</b> {{company_recent}}</li>
      <li><b>This role:</b> {{role_context}}</li>
    </ul>
  </div>
</div>

<div class="card">
  <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1.5" fill="#0f3b5f"/></svg>What they need → your match<span class="tag">Source: {{match_source}}</span></h2>
  <div class="map">
    <div class="need hd">They need</div><div></div><div class="have hd">You bring</div>
    <div class="need">{{need_1}}</div><div class="arr">→</div><div class="have">{{have_1}}</div>
    <div class="need">{{need_2}}</div><div class="arr">→</div><div class="have">{{have_2}}</div>
    <div class="need">{{need_3}}</div><div class="arr">→</div><div class="have">{{have_3}}</div>
    <div class="need">{{need_4}}</div><div class="arr">→</div><div class="have">{{have_4}}</div>
    <div class="need">{{need_5}}</div><div class="arr">→</div><div class="have">{{have_5}}</div>
    <div class="need">{{need_6}}</div><div class="arr">→</div><div class="have">{{have_6}}</div>
    <div class="need">{{need_7}}</div><div class="arr">→</div><div class="have">{{have_7}}</div>
  </div>
</div>

<div class="card">
  <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="8.5" y="14" width="7" height="7" rx="1"/><path d="M6.5 10v2h11v-2M12 12v2"/></svg>{{flow_title}}<span class="tag">TALKING POINT: likely pattern, not {{company}}'s confirmed design</span></h2>
  <svg viewBox="0 0 760 152" style="max-height:2.0in;display:block" width="100%" font-family="IBM Plex Sans" font-size="9.2">
    <defs><marker id="a" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#5b6b7b"/></marker></defs>
    <rect x="2" y="6" width="132" height="112" rx="6" fill="#eef4fa" stroke="#9fb6cc"/>
    <text x="68" y="21" text-anchor="middle" font-weight="700" fill="#0f3b5f">{{in_label}}</text>
    <text x="10" y="40" fill="#1d2733">{{in_1}}</text>
    <text x="10" y="56" fill="#1d2733">{{in_2}}</text>
    <text x="10" y="72" fill="#1d2733">{{in_3}}</text>
    <text x="10" y="88" fill="#1d2733">{{in_4}}</text>
    <rect x="168" y="6" width="236" height="112" rx="6" fill="#e3f1ee" stroke="#2a9d8f" stroke-width="1.4"/>
    <text x="286" y="21" text-anchor="middle" font-weight="700" fill="#1e6f65">{{core_label}}</text>
    <rect x="178" y="30" width="105" height="38" rx="4" fill="#fff" stroke="#9fd3cb"/>
    <text x="230" y="45" text-anchor="middle" font-weight="600">{{core_1}}</text>
    <text x="230" y="58" text-anchor="middle" fill="#5b6b7b" font-size="8.2">{{core_1_sub}}</text>
    <rect x="290" y="30" width="105" height="38" rx="4" fill="#fff" stroke="#9fd3cb"/>
    <text x="342" y="45" text-anchor="middle" font-weight="600">{{core_2}}</text>
    <text x="342" y="58" text-anchor="middle" fill="#5b6b7b" font-size="8.2">{{core_2_sub}}</text>
    <rect x="178" y="74" width="217" height="38" rx="4" fill="#fff" stroke="#e9a28f"/>
    <text x="286" y="89" text-anchor="middle" font-weight="600" fill="#b4452a">{{guard_label}}</text>
    <text x="286" y="102" text-anchor="middle" fill="#5b6b7b" font-size="8.2">{{guard_sub}}</text>
    <rect x="438" y="6" width="138" height="112" rx="6" fill="#f3effa" stroke="#a99bd0"/>
    <text x="507" y="21" text-anchor="middle" font-weight="700" fill="#4b3b8f">{{mid_label}}</text>
    <text x="446" y="40">{{mid_1}}</text>
    <text x="446" y="56">{{mid_2}}</text>
    <text x="446" y="72">{{mid_3}}</text>
    <text x="446" y="88">{{mid_4}}</text>
    <rect x="610" y="6" width="146" height="112" rx="6" fill="#fdf3e6" stroke="#e0b878"/>
    <text x="683" y="21" text-anchor="middle" font-weight="700" fill="#8a5a12">{{out_label}}</text>
    <text x="618" y="40">{{out_1}}</text>
    <text x="618" y="56">{{out_2}}</text>
    <text x="618" y="72">{{out_3}}</text>
    <text x="618" y="88">{{out_4}}</text>
    <path d="M136 62 H164" stroke="#5b6b7b" stroke-width="1.6" marker-end="url(#a)"/>
    <path d="M406 62 H434" stroke="#5b6b7b" stroke-width="1.6" marker-end="url(#a)"/>
    <path d="M578 62 H606" stroke="#5b6b7b" stroke-width="1.6" marker-end="url(#a)"/>
    <rect x="168" y="126" width="236" height="20" rx="4" fill="#0f3b5f"/>
    <text x="286" y="140" text-anchor="middle" fill="#fff" font-size="8.6">{{bar_left}}</text>
    <rect x="438" y="126" width="318" height="20" rx="4" fill="#5b6b7b"/>
    <text x="597" y="140" text-anchor="middle" fill="#fff" font-size="8.6">{{bar_right}}</text>
    <path d="M286 118 V124" stroke="#5b6b7b" stroke-width="1.4"/>
    <text x="2" y="140" font-size="8.2" fill="#5b6b7b">{{pitch_1}}</text>
    <text x="2" y="150" font-size="8.2" fill="#5b6b7b">{{pitch_2}}</text>
  </svg>
</div>

<div class="row">
  <div class="card" style="flex: 1.1;">
    <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><path d="M4 5h16v11H8l-4 4z"/></svg>Stories to tell<span class="tag">From your resume + prior rounds. Add your own results</span></h2>
    <div class="story"><div class="num">1</div><div><span class="t">{{story_1_title}}:</span> {{story_1}} <span class="use">→ {{story_1_use}}</span></div></div>
    <div class="story"><div class="num">2</div><div><span class="t">{{story_2_title}}:</span> {{story_2}} <span class="use">→ {{story_2_use}}</span></div></div>
    <div class="story"><div class="num">3</div><div><span class="t">{{story_3_title}}:</span> {{story_3}} <span class="use">→ {{story_3_use}}</span></div></div>
    <div class="story" style="margin-bottom:0"><div class="num">4</div><div><span class="t">{{story_4_title}}:</span> {{story_4}} <span class="use">→ {{story_4_use}}</span></div></div>
  </div>
  <div class="card" style="flex: 1;">
    <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><circle cx="12" cy="12" r="9"/><path d="M9.5 9a2.5 2.5 0 1 1 3.5 2.3c-.7.3-1 .9-1 1.7M12 17h.01"/></svg>Ask {{ask_name}}</h2>
    <ol class="q">
      <li>{{q_1}}</li>
      <li>{{q_2}}</li>
      <li>{{q_3}}</li>
      <li>{{q_4}}</li>
      <li>{{q_5}}</li>
    </ol>
  </div>
</div>

<div class="card">
  <h2><svg viewBox="0 0 24 24" fill="none" stroke="#0f3b5f" stroke-width="2.2"><path d="M4 12a8 8 0 1 0 2.3-5.7M4 4v4h4"/></svg>Close the loop from {{prior_round}}</h2>
  <div class="fu">
    <ul>
      <li><b>{{loop_1_title}}:</b> {{loop_1}}</li>
      <li><b>{{loop_2_title}}:</b> {{loop_2}}</li>
    </ul>
    <ul>
      <li><b>{{loop_3_title}}:</b> {{loop_3}}</li>
      <li><b>{{loop_4_title}}:</b> {{loop_4}}</li>
    </ul>
  </div>
</div>

<div class="warn">
  <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="#b4452a" stroke-width="2.2"><path d="M12 3l10 18H2z"/><path d="M12 10v5M12 18h.01"/></svg>
  <span>{{warn_1}}</span><span>·</span><span>{{warn_2}}</span><span>·</span><span>{{warn_3}}</span>
</div>

<div class="src">Sources: {{sources}}</div>

</div></body></html>
```
