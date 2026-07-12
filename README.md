# demo-symptom-led-discovery

## Symptom to Product Discovery Prototype Writeup

### Scope

- Built three symptom paths: sleep, hay fever, headache
- Focused on what generalizes to any symptom, not on covering every one, intent classification, layered escalation, trust first commerce
- Guided mode only activates for natural language i.e., conversational phrasing. Easy to integrate and turn off when user doesnt need it.
- A bare keyword like "sleep" or "headache tablets" always goes to the normal results grid, even though it contains a symptom word, because knowing the product and not knowing what you need are two different problems

### Decisions I am most proud of

- The escalation model treats severity as a spectrum, not a single on or off switch. Mild goes straight to results. Ambiguous cases get up to two capped follow up questions, and choosing "not sure" ends things immediately with a stronger pharmacist nudge, instead of pushing someone to guess. Only a specific red flag phrase gets one confirmation question before anything escalates, and if the person walks that back, the flow downgrades rather than forcing a full stop for something that turned out milder.

- Showing several category segments instead of one single best product or usual search results: Something like hay fever or flu rarely has one fix, relief usually comes from a mix, something for the immediate symptom, something for comfort, sometimes just a device or environment change. Since everything shown is OTC, there is low risk in presenting the full range and letting the person understand what fits and why, that choice is exactly what a guided experience should protect, not remove. However, still gently flagging the need for a healthcare worker interaction is esential.


### The biggest trade off

- The "often paired together" recommendation gets suppressed the moment someone flags they are already taking something else for the same issue.
- Concurrent medication is a real interaction risk signal, not a mild caution, and recommending an extra purchase on top of that risk is exactly the wrong instinct.
- This costs a larger completed sale, but it is a real, working example of trust over revenue at one specific moment, not just a value stated in the abstract.

### What I would do differently with more time

- Right now, guided discovery lives inside the main search bar, and it only shows itself if someone happens to phrase things conversationally on the first try. With more time, I would build this as its own separate surface. It could notice a pattern across a few related searches, or offer a quiet, dismissible nudge during ordinary browsing, something like "looking for something for sleep, we can help narrow it down"
That way people discover the feature through low pressure, repeated exposure, rather than one single make or break first attempt
- Since the whole value of this feature is trust, earning it gradually feels more genuine than requiring someone to stumble into the right sentence on the first try
- Build a real bundling and monetization layer once the feature has actually earned trust, not before. Today, people do not expect a conversation to end in a purchase, describing a symptom feels like asking for help, not starting a transaction. That is changing fast with agentic commerce, and healthcare will be won on trust more than convenience in that shift. Getting the sequence right now, trust first, monetization second, means this feature is ready to capture that opportunity later instead of burning trust trying to capture it too soon.

