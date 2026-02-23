# Understanding Data Science Lifecycle

## Part A: README Documentation

### 1) Explaining the Question → Data → Insight Lifecycle

Data science should begin with a clear question, not with tools. A good question defines the decision that needs support, the people affected, and what success looks like. Without that, analysis becomes activity without direction: you can still build charts or models, but you may answer the wrong problem.

The data phase is where evidence is gathered and understood. Data is not automatically trustworthy just because it exists. Before analysis, we need to understand what each field represents, how it was collected, which values are missing, what time period it covers, and what biases may be built into it. This step protects us from false confidence and ensures we are using evidence that actually matches the question.

Insight is what emerges when exploration connects evidence back to the original decision. Insight is more than a statistic or a graph. It explains what is happening, why it likely matters, and what action should be considered next. In other words, a result becomes an insight only when it is interpretable, decision-relevant, and grounded in the context of the question.

These steps are connected as a flow:

- The **question** determines what evidence is relevant.
- The **data** determines what can be credibly answered.
- The **insight** translates findings into decisions.

If any step is weak, the entire lifecycle weakens. A vague question leads to irrelevant data. Poorly understood data leads to misleading analysis. Unclear insight leads to no decision impact.

---

### 2) Applying the Lifecycle to a Project Context

#### Project Context: Reducing Monthly Churn for a Subscription Learning Platform

#### Question
Which user behaviors in the first 30 days are most associated with cancellation by day 90, and what can the product team change to reduce churn?

This question is decision-focused because the company can act on onboarding, content recommendations, and engagement strategies.

#### Data Needed

- **Product usage data** (app/web event logs): session frequency, lesson completion, time-on-platform, days active in first 30 days.
- **Subscription data** (billing system): plan type, trial start/end, renewal dates, cancellation dates.
- **User profile data** (CRM/onboarding forms): learner goals, preferred topics, experience level.
- **Support interaction data** (help desk): complaint categories, response time, unresolved ticket flags.

What this data represents:

- Engagement intensity and consistency
- Pricing and renewal behavior
- User intent and expectations
- Friction points that may drive cancellation

Potential sources include internal product analytics tools, payment platform exports, CRM tables, and support system logs.

#### Useful Insight for Decision-Making

A useful insight would not just say "churn is 18%." It would identify an actionable pattern, for example:

> Users who complete fewer than 3 lessons and have no activity in week 2 are significantly more likely to cancel before day 90, especially among trial users on the basic plan.

Why this is useful:

- It points to a specific at-risk segment.
- It suggests clear actions (week-2 re-engagement campaign, onboarding changes, lesson recommendation nudges).
- It allows measurement of impact after intervention.

---

## Part B: Video Walkthrough (~2 Minutes)

### What I Will Cover in the Video

1. A quick walkthrough of this README structure.
2. How the lifecycle flows from **Question → Data → Insight**.
3. Why each step protects the quality of decisions.
4. The churn example showing how the framework works in a real project context.
5. The scenario-based reasoning response below.

### Scenario-Based Reasoning (Mandatory)

**Scenario:** You have a dataset with dozens of columns but no clear problem statement. A teammate wants to start modeling and visualizing immediately.

**My response using Question → Data → Insight:**

I would pause modeling and align on the question first. I would ask: "What decision are we trying to improve, for whom, and by when?" Without this, we risk optimizing for patterns that are interesting but not useful.

Next, I would move to data understanding before heavy analysis: define what each column means, check missingness, validate time ranges, identify proxies vs true outcomes, and assess data quality. This prevents us from building conclusions on noisy or irrelevant fields.

The main risks of skipping steps are:

- Producing technically strong outputs that answer no real business question.
- Misinterpreting columns and drawing false conclusions.
- Wasting time on models that cannot drive action.
- Creating stakeholder mistrust when results are not explainable.

To realign the work, I would propose a short framing session: agree on one priority question, define success criteria, then select only the data needed for that question. After that, exploration and modeling become purposeful, and insights are more likely to be actionable.

---

## PR Submission Checklist

- [x] README explains the lifecycle in my own words.
- [x] README applies the lifecycle to one realistic project context.
- [x] README includes scenario-based reasoning content for the video response.
- [ ] Record and upload ~2-minute screen-capture walkthrough.