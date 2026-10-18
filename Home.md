<html><head></head><body><p><strong><span>For your team of four, I’d build an Apertus classification API with a small review dashboard.</span></strong><span> Use </span><strong><span>digitalisation monitoring as the main demo</span></strong><span>, alongside classification into the supplied APS topic hierarchy.</span></p><p><span>The strongest result would be a working service with credible evaluation, multilingual examples, and outputs OpenParlData could integrate.</span></p><h2><span>1. What you should build</span></h2><p><span>The slides ask for </span><strong><span>two types of classification</span></strong><span>, explainable results, and human correction. The minimum language target is </span><strong><span>German, French and Italian</span></strong><span>, across parliament levels. </span><a href="https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md"><span>Official challenge slides</span></a></p><div><div><div>
Component | What your prototype should do
-- | --
Standard topics | Assign an affair to the supplied APS chapter → topic hierarchy: 22 chapters and 165 topics.
Custom topics | Let a user define a topic, such as digitalisation, and identify relevant affairs without retraining.
Evidence and review | Show the source passage supporting each suggestion, link to the original affair, and allow a person to correct the label.

</div></div></div><h2><span>6. Your five-minute pitch</span></h2><p><span>Build the pitch around one concrete user: </span><strong><span>someone monitoring digitalisation across Swiss parliaments</span></strong><span>.</span></p><ol start="1"><li><strong><span>Problem — 30 seconds:</span></strong><span> incompatible topic schemes and multilingual wording make monitoring laborious.</span></li><li><strong><span>Live demo — 2 minutes:</span></strong><span> show German, French and Italian affairs with shared topics and supporting passages.</span></li><li><strong><span>Custom topic — 45 seconds:</span></strong><span> introduce or change a definition and run it without retraining.</span></li><li><strong><span>Evidence — 1 minute:</span></strong><span> show your measured results, one failure case, and the human correction workflow.</span></li><li><strong><span>Integration — 45 seconds:</span></strong><span> show the API, reproducible setup and measured scaling estimate.</span></li></ol><p><strong><span>Your immediate priorities are the Apertus connection, the data sample, the evaluation set, and the shared response schema.</span></strong><span> TERMDAT can help with terminology later. Audio features from ElevenLabs would add little to this MVP.</span></p></body></html>**For your team of four, I’d build an Apertus classification API with a small review dashboard.** Use **digitalisation monitoring as the main demo**, alongside classification into the supplied APS topic hierarchy.

The strongest result would be a working service with credible evaluation, multilingual examples, and outputs OpenParlData could integrate.

## 1. What you should build

The slides ask for **two types of classification**, explainable results, and human correction. The minimum language target is **German, French and Italian**, across parliament levels. [[Official challenge slides](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)

| Component | What your prototype should do |
|---|---|
| **Standard topics** | Assign an affair to the supplied **APS chapter → topic** hierarchy: 22 chapters and 165 topics. |
| **Custom topics** | Let a user define a topic, such as digitalisation, and identify relevant affairs **without retraining**. |
| **Evidence and review** | Show the source passage supporting each suggestion, link to the original affair, and allow a person to correct the label. |

**Suggested demo flow:** select an affair → see its standard topics and supporting text → enter a custom topic definition → find relevant affairs across languages and parliaments.

## 2. Divide the work like this

Give each person an independently deliverable component immediately.

| Person | Ownership | Concrete deliverable |
|---|---|---|
| **You: model and classification** | Apertus connection, prompts, structured output, standard and custom classification | A function that accepts affair text and returns validated classifications with evidence |
| **Person 2: data and backend** | Download samples, fetch texts/documents, clean HTML, preserve IDs, cache results, expose API | A clean dataset and working classification endpoint |
| **Person 3: evaluation and topic definitions** | Define digitalisation scope, prepare reference labels, establish baseline, analyse errors | A small trustworthy evaluation with results by language |
| **Person 4: interface and demo** | Review dashboard, filters, correction controls, deployment, pitch preparation | A complete user journey and reliable five-minute demo |

**Agree on the input/output format in the first 20 minutes.** Person 4 should build against mock responses while the model and data work happen.

A useful shared response includes:

`affair_id`, `language`, `topic_codes`, `custom_topic_match`, `evidence`, `needs_review`, and model/prompt/taxonomy versions.

## 3. Technical approach

### A. Start with a manageable data sample

Cache approximately **300–500 affairs**, with examples in DE/FR/IT and from federal, cantonal and municipal parliaments.

Start from the [[challenge data directory](https://files.openparldata.ch/hackapertus/)](https://files.openparldata.ch/hackapertus/) and use the [[OpenParlData API](https://api.openparldata.ch/documentation?utm_source=chatgpt.com)](https://api.openparldata.ch/documentation) for missing content and the live demo.

For model input, use:

- **Federal affairs:** title + submitted text + reasoning.
- **Cantonal/municipal affairs:** title + extracted document text.

The data already provides extracted document text; some fields need HTML cleaning. Join records using **`openparldata_id`**. Keep existing topic labels out of the classifier’s input when evaluating it. [[Dataset documentation](https://files.openparldata.ch/hackapertus/README.md)](https://files.openparldata.ch/hackapertus/README.md)

### B. Get a simple Apertus baseline working first

For standard classification:

1. Put the compact APS hierarchy—topic codes and names grouped under chapters—into the prompt.
2. Provide the affair’s text in its original language.
3. Ask Apertus to return relevant **allowed topic codes** and supporting passages.
4. Validate the codes and evidence in your application.
5. Derive the parent chapter from the selected topic in code.

Start with **one model call containing the whole hierarchy**. If evaluation shows this is inadequate, try a two-stage approach: shortlist several chapters, then classify among their topics. Keeping several candidate chapters reduces the risk of excluding the correct topic too early.

**Fine-tuning should be a later option.** Prompt-based classification gets you to a measurable prototype quickly and supports the requirement to add custom topics without retraining.

### C. Make custom topics definition-based

A custom topic should include a name, definition, inclusions and exclusions.

For digitalisation, the organiser’s reference scope includes e-government, cybersecurity, AI, data protection, digital media and broadband. Put that scope explicitly into the prompt. [[Dataset documentation](https://files.openparldata.ch/hackapertus/README.md)](https://files.openparldata.ch/hackapertus/README.md)

Return **match / no match / insufficient evidence**, with a supporting passage.

This gives you a useful demo moment: someone changes the definition or adds another topic, and the same service processes it immediately.

### D. Build for review and reuse

Use **Python + FastAPI**, a simple database/cache, and whichever UI framework your team already knows. FastAPI and PostgreSQL also align with the organiser’s reference production stack. [[Official slides](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)

Store model outputs and their provenance. Show uncertain cases as needing review; **do not present a model-generated “95% confidence” as a validated probability**.

## 4. Evaluation is where you can distinguish yourselves

**There are two important traps in the supplied data:**

- **The APS spreadsheet contains the taxonomy, but no supplied affairs have APS labels.** The existing federal labels belong to the different, 28-category Curia Vista scheme.
- **The 3,433 digitalisation examples are positives only.** An affair missing from that list is not automatically a negative. The small DVS list also substantially overlaps this dataset. [[Official dataset README](https://files.openparldata.ch/hackapertus/README.md)](https://files.openparldata.ch/hackapertus/README.md)

I would use this evaluation plan:

| Test | Practical approach |
|---|---|
| **APS classification** | Hand-label around **40–60 diverse affairs**, with the challenge owner reviewing ambiguous cases. Report chapter/topic results and which topics your sample covers. |
| **Digitalisation detection** | Build **60–100 checked examples** containing positives and negative candidates from matching parliaments and periods. Include difficult negatives, not just obviously unrelated affairs. |
| **Multilingual behaviour** | Report results separately for DE/FR/IT. For a few officially translated affairs, check whether the predictions remain consistent across languages. |
| **Scalability** | Measure latency, tokens and throughput on a batch; use those measurements to estimate processing 300,000 affairs. |

Keep a development sample and a separate final test sample. **All translations of the same affair must stay in the same split.**

Compare a simple keyword baseline against Apertus **on the same test items**. For digitalisation, show precision, recall and F1. Clearly label these as results on your sampled test set.

## 5. Work backwards from tomorrow’s deadline

The published schedule lists **submission on Monday, 19 October at 14:30**, followed by partner pitches from 15:00. The challenge specifies a five-minute pitch/demo. [[Hack Apertus](https://hackapertus.ch/regions/bern-liebefeld?utm_source=chatgpt.com)](https://hackapertus.ch/regions/bern-liebefeld?utm_source=chatgpt.com) [[Challenge slides](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)](https://hackapertus-topic-classification-5c233f.gitlab.io/slides.md)

| When | Target |
|---|---|
| **First 30 minutes** | Confirm Apertus endpoint/model access, topic-label expectations, and shared input/output schema. |
| **Today, early afternoon** | Fetch samples; get the first classification call working; UI operates on mock responses; evaluation set preparation underway. |
| **Today, late afternoon** | Connect the full pipeline and evaluate the baseline. |
| **This evening** | Fix the main errors; make standard topics, custom topics and evidence work together. Cache demo examples. |
| **Tomorrow morning** | Run the final evaluation and throughput measurement; finish README and deployment instructions. |
| **Tomorrow, 12:00 onwards** | Freeze features, rehearse, record a backup demo, and prepare submission. |

## 6. Your five-minute pitch

Build the pitch around one concrete user: **someone monitoring digitalisation across Swiss parliaments**.

1. **Problem — 30 seconds:** incompatible topic schemes and multilingual wording make monitoring laborious.
2. **Live demo — 2 minutes:** show German, French and Italian affairs with shared topics and supporting passages.
3. **Custom topic — 45 seconds:** introduce or change a definition and run it without retraining.
4. **Evidence — 1 minute:** show your measured results, one failure case, and the human correction workflow.
5. **Integration — 45 seconds:** show the API, reproducible setup and measured scaling estimate.

**Your immediate priorities are the Apertus connection, the data sample, the evaluation set, and the shared response schema.** TERMDAT can help with terminology later. Audio features from ElevenLabs would add little to this MVP.