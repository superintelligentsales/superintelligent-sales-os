# Why change fails

Use for red flag detection in a change plan (section 7), pattern analysis in a stall diagnosis, and explaining failure patterns to a user.

**Credits and caution.** Kotter's 8 steps and his account of why transformations fail are John Kotter's. ADKAR is Prosci's. Both are explained here in our own words. Statistics are quoted as the source material reports them, with the publisher where one is named. They have not been re-verified, and several come from vendor articles, not primary research. Confirm a figure before putting it in front of a client. Published cases are described without company names.

**Fit with the rest of the skill.** This file adds the reasoning behind the red flag table and the nine failure patterns in `operating-playbook.md`. Where a fix here would break a hold condition (for example publishing adoption comparisons, or training before the system is frozen), the hold condition wins.

## Contents

- Two levels of failure
- Organizational failure
- Individual adoption failure
- Pattern analysis: quick map
- Worked example (anonymized)
- Lessons from published cases (names removed)
- Rule of thumb

## Two levels of failure

The source reports that studies have long put the share of change initiatives missing their objectives at about 50 to 70%. Failures come from two levels, and a diagnosis has to check both.

- **Organizational:** strategy, leadership and resources. The change was launched on a weak foundation.
- **Individual:** behavior, skill and motivation. The foundation was sound and people still did not work the new way.

Kotter's steps show which leadership action was missed. ADKAR shows where an individual or group is stuck. Use them together.

## Organizational failure

### Causes

Unclear strategy or vision. Weak executive sponsorship. A plan that is rigid or short of resources. A culture that pulls against the change. These set up trouble before any end user is involved.

### Early warning signs

| Sign | What it usually means |
|---|---|
| Vague goals; teams drifting; priorities diverging | No clear vision or defined outcome |
| Inconsistent messages or long silences from leaders | Unclear strategy or fading commitment |
| The top leader or function head is not visibly leading | The change is not a real priority |
| A mid-level sponsor, or a committee with no single owner | Teams will pull in different directions |
| Timeline or budget strain appears early | The plan was unrealistic |
| Testing or training cut to save time | Speed is being bought with risk. The source cites published system rollouts where this led to missed orders and large losses |
| "Everything is fine" from leaders despite visible risks | Risks are being underestimated or ignored. Over-optimism at the top usually comes before trouble |

### Where ADKAR is weak

Awareness and Desire, across the whole workforce. With no clear vision, people do not know why the change is needed or where it is going, and they default to how things are. When leaders delegate the change and step back, people correctly read it as low priority or optional. Reinforcement fails at this level too: if leaders' decisions, rewards and follow-up do not keep backing the change, early momentum fades. Handing a transformation entirely to IT or a project team produces siloed effort and low credibility.

### Kotter steps missed

| Step | How it is missed |
|---|---|
| 1. Urgency | Leaders overestimate how much urgency they have created and underestimate how hard it is to move people out of their comfort zone. The source reports Kotter's observation that more than half of companies fail here |
| 2. Coalition | Sponsorship is weak or divided. If the top leader is not a real advocate, there is no group with the weight to push through resistance |
| 3. Vision | No easy-to-grasp picture of the future. People are confused or skeptical about direction |
| 4. Communicating the vision | Too little, one-way, full of jargon. Kotter's observation, as the source reports it: leaders under-communicate by a factor of ten or more |
| 5 and 8 (secondary) | No resources or obstacle removal; the change is never tied to culture and incentives |

The main pattern: urgency was not widely felt, leaders did not fully commit, and the vision was not clear or not communicated.

### Fixes

1. **Write the vision and strategy first.** Define what the change is and how it will unfold before the technical plan runs ahead. Assess risks and likely resistance. Produce a short vision statement and roadmap and share them, so everyone knows the purpose and the path.
2. **Get active sponsorship.** The sponsor models commitment, aligns other leaders and makes timely decisions that clear the way. If sponsorship is missing, escalate, and recruit a group of credible, committed leaders who will carry the case across functions. See `roles-and-sponsor-effectiveness.md`.
3. **Communicate early, often and honestly.** Short, clear, repeated messages on why, what and how. If you think you have said it enough, you have not. Make it two-way: forums where leaders listen and adjust. Tailor by group. Use stories and the human side, not only the rational case.
4. **Plan for flexibility and resource the people side.** Treat the plan as a living document with interim milestones you can adjust. Budget time and money for training, coaching and stakeholder work as essentials. If teams are overwhelmed or skill gaps show early, slow down, add support or cut scope. The source cites Prosci research that initiatives with excellent change management meet their objectives far more often than those with poor change management (reported as 88% against 13%). Pilot, phase the rollout and train before the crisis, not after.
5. **Align culture and incentives.** If the culture rewards stability, people will not take risks. Model the behavior, recognize teams that take it up, put change goals into performance goals, and check that incentives do not work against the change. Update policies, onboarding and leadership development so the new way is the easy way. The source cites one published case where shifting internal measures from on-time delivery to usage and outcomes was followed by a large rise in adoption.

## Individual adoption failure

A sound strategy with engaged leaders can still fail one person at a time. Technology delivers nothing unless people choose to use it.

### Early warning signs

| Sign | What it usually means |
|---|---|
| Questions drop off after the announcement or training | Disengagement, not understanding. Silence is avoidance |
| Everyone nods in the meeting; nobody pushes back | Passive compliance covering private resistance |
| The talk at the coffee machine differs from the talk in the meeting | People are not on board |
| More grumbling, cynical jokes, confusion in private chats | Same |
| Workarounds and shadow systems; personal spreadsheets kept alongside the new tool | They cannot use the new way or do not trust it |
| Logins fall after launch; key fields stay empty | Low adoption you can measure |
| Help requests and error rates stay high well past launch | Knowledge or Ability gaps were not closed |
| Pulse scores show low confidence; "I'll wait it out" | Desire is low |
| AI: months in, only a small share of users use the tool's real capabilities | People are stuck at low proficiency |

### Where ADKAR breaks

- **Desire.** The source cites a figure that 68% of failed changes stall here. It traces to a vendor article, so treat it as soft. The cause: the organization argued the business case and ignored the emotional side. People see no personal benefit, or fear losing status or comfort. Even trained, informed people then choose not to adopt. Example: a tool that automates part of someone's role will be quietly undermined until their worry is addressed.
- **Knowledge and Ability.** People want to change and cannot. Common in technology change because the learning curve is underestimated. The source cites a Prosci study of AI adoption in which user proficiency was the largest single challenge (38% of failure points), with steep learning curves (22%) and inadequate training or support (6%) inside that. Signs: errors, people unsure of the steps, features avoided.
- **Reinforcement.** People revert without it. Declaring victory at go-live and moving on is the classic error. Example: usage holds for a month under leadership pressure, then drops six months later because leaders stopped asking.

These often fail in sequence: first Desire, or past Desire and then Ability, or through go-live and then Reinforcement. Find the weakest element for each group and act on that one.

### Kotter steps missed

| Step | Symptom when it was missed |
|---|---|
| 4. Communicating the vision | People still misunderstand why the change is happening; rumors spread. They got one announcement or a dry memo |
| 5. Empowering action | Skill gaps; too little training or support; managers blocking; old processes or bad data making the new way hard |
| 6. Short-term wins | "All this effort and no payoff." Motivation fades in a long change |
| 7. Consolidating gains | A decent launch, then training and meetings stop and old habits return |
| 8. Anchoring in culture | "That was last year's initiative." Reviews, team norms and leader behavior still favor the old way |

Example reading: a rollout with real urgency and a good leadership group (steps 1 to 3) that still fails to change behavior points to step 4 (communication was one-way) or step 5 (people felt unsupported). Decent early adoption that fades after a year points to steps 7 and 8.

### Fixes

1. **Build Awareness and Desire through involvement and WIIFM.** Start with purpose and what is at stake, using stories, not only numbers. Involve people in shaping the change: focus groups, pilot testing, champion networks. Show that feedback was acted on: "You said X was a pain point, so we changed the process." Answer "what is in it for me" at every level, in role-specific terms. Name the fears (job, status, looking incompetent) and answer them. Managers and champions are the best carriers.
2. **Give targeted training and support.** Training is a continuing effort, not one event. Make it role-specific and mixed in format: hands-on sessions, short modules, peer mentoring, job aids. Just-in-time help beats a webinar weeks ahead that is forgotten by launch. Add floor support at launch, a place to ask questions, and drop-in clinics. Make asking for help normal. Give people a safe place to practice. When error rates are high, add coaching and practice; do not blame the user. Timing follows the rule in `training-and-capability.md`: build familiarity early, but do not build or deliver task training on a system that is not frozen.
3. **Use managers and champions to reinforce.** Managers are the main driver of engagement in a change. Bring them on board first, then give them talking points, an FAQ and a checklist. They check in on how people are coping, not only on tasks. Peer champions model the new way, help colleagues one to one, celebrate small wins and gently call out old habits. Both need visible backing from senior leaders.
4. **Align incentives and accountability.** Until adoption counts, it will not happen. Set specific adoption measures and include them in reviews. Recognition matters as much as money: tell the story of the person who used the new system to win. Team dashboards and friendly competition can help, but only after the shared definition of adoption is settled (hold condition). Where the change is mandatory, accountability starts gently (reminders, more help) and becomes firm if refusal persists. What happens to an individual who will not adopt is a decision for the sponsor and HR, not for the coach. Make the right way the easy and rewarded way.
5. **Measure by stage and adjust.**

| Stage | What to watch |
|---|---|
| Awareness | Are people asking questions and mentioning the change in meetings? |
| Desire | Voluntary take-up: optional sessions, pilots |
| Knowledge and Ability | Error rates, help requests, speed in the new way against the old |
| Reinforcement | Usage still holding at 90 and 180 days |

Treat adoption data as seriously as budget and schedule. When a measure flags a problem, act quickly: coach the lagging team, simplify the step everyone trips on, clear up the misunderstood rule. Low Awareness: another round of sponsor communication. Low Desire: rework the message and the WIIFM. Low Ability: more training and practice. Weak Reinforcement: more check-ins and recognition.

6. **Sustain and normalize.** Update standard procedures so the official way is the new way. Put it in onboarding. Leaders use the new tools themselves. Retire or lock the old system after a fair transition. Keep telling success stories. Name an owner for a sustainment plan after go-live so reinforcement does not lapse.

## Pattern analysis: quick map

| What you see | Level | ADKAR | Kotter step to revisit | First move |
|---|---|---|---|---|
| Nobody can say why we are doing this | Organizational | Awareness | 1, 3, 4 | Sponsor restates the case and the picture of the future |
| Leaders give different messages or go quiet | Organizational | Awareness, Desire | 2 | Sponsor alignment; coalition map |
| "This is optional" | Organizational | Desire | 2 | Sponsor visibility; ABCs gap analysis |
| Steps cut to hit the date | Organizational | Knowledge, Ability | 5 | Reset scope or timeline; restore testing and training |
| Nods, silence, cynicism | Individual | Desire | 4 | Two-way conversations; WIIFM; address fears |
| Workarounds and shadow systems | Individual | Ability or Desire | 5 | Find out whether they cannot or will not; simplify; support |
| Errors and help requests stay high | Individual | Knowledge, Ability | 5 | Role-specific practice and coaching |
| Good launch, then fade | Individual | Reinforcement | 6, 7 | Wins, manager check-ins, measures in reviews |
| "Last year's initiative" | Both | Reinforcement | 8 | Procedures, onboarding, incentives, retire the old way |

Pair this with the change equation check and the ACE lens in `integrated-methodology.md`.

## Worked example (anonymized)

A B2B sales team gets a new CRM. The source reports that about half of CRM projects miss their intended value because of poor user adoption. Early signs: reps keep personal spreadsheets, enter the minimum and call the system extra work. Root cause: Desire and Ability together. Leaders sold it as better management reporting, which reps do not care about, and gave one training session that did not stick.

The repair:

- Restate the benefit for reps: it helps them find the best leads and close more (Desire).
- Remove unneeded fields (an Ability obstacle).
- Add step-by-step guidance inside the tool (Ability; less fear of errors).
- Publicly recognize reps who used it to win (Reinforcement).
- Run pipeline reviews from CRM data only, so use is not optional (accountability).

## Lessons from published cases (names removed)

- A leadership team rushed a large system rollout. Serious defects followed, with lost sales on top of project costs. Lesson: an unrealistic timeline is an organizational failure, visible early.
- A company cut testing to hit a date and could not ship orders in its peak season. Lesson: cutting preparation is a warning sign in itself.
- After an acquisition, a company attempted a system consolidation with weak design, integration planning and controls. Operations were disrupted and the system was later abandoned. Lesson: scope beyond what the business can absorb, with weak governance, turns into frontline chaos.
- A company underestimated the complexity of a new system and under-trained users. Core operations were disrupted, staff went back to manual work, and outside help was needed. Lesson: pilot, phase and train before launch, not after.
- A new chief executive led a culture shift by personal example and storytelling, and the company's innovation recovered. Lesson: leaders modeling the change is the lever.
- A rollout of collaboration tools used a group of peer ambassadors who shared use cases and tips, and usage rose. Lesson: people learn best from peers.

## Rule of thumb

The source repeats a practitioner saying that success in a technology change is about 20% technology and 80% people. Use it to open a conversation, not as a statistic. The working version: make sure people understand, want, can, and will keep doing it.
