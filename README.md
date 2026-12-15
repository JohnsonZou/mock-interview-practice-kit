# Mock interview practice kit · 模拟面试练习包

[中文练习卡](中文练习卡.md) · [English cards](#pick-a-card) · [Printable scorecard / 双语复盘表](scorecard.md)

拿出 15 分钟，和同伴练一次项目追问。选一张卡，先作答，再展开追问。中英文题目一一对应，方便中途换语言。所有案例均为虚构，无需安装软件、注册或上传简历。

A 15-minute drill for two people. Pick one fictional case, answer out loud, then open the follow-ups. Working alone? Read the follow-ups one at a time and take notes. No account, recording, or software is needed.

## Run one round

| Time | Candidate | Interviewer |
| --- | --- | --- |
| 0–2 min | Pick a case. Mark what you personally did. | Choose two follow-ups without showing them. |
| 2–4 min | Answer once. Stick to the facts on the card. | Write down a sentence you could verify. |
| 4–8 min | Answer the two questions. Say when evidence is missing. | Ask one question in the other language if useful. |
| 8–11 min | Identify a claim you need to narrow. | Score the first attempt on the [worksheet](scorecard.md). |
| 11–15 min | Try a 60-second answer with one change. | Score again. Quote the sentence that improved. |

Use fictional details throughout. Get everyone’s consent before recording or transcribing a practice session. No employer questions or confidential project data are needed.

## Pick a card

### 01 / Engineering · Can you defend the number?

You wrote a reconciliation check for a new billing export. Your teammate built the faster query. In one replay, 24 of 1,200 invoices differed from the old export. You traced 18 to a time-zone cutoff. Six are still unexplained.

**Opening question** — What did you do to decide whether the new export was ready?

<details>
<summary>Interviewer questions and a worked example</summary>

1. Can you call this a 75% improvement? What is the denominator?
2. A teammate wants to ship before you check the last six. What would you do?
3. 哪一项工作是你自己完成的？你会拿什么证据说明？

**Listen for** a distinction between finding a cause and fixing an error. The 18 cases are 75% of the mismatches and 1.5% of the replay. Neither number measures query speed.

**Try a second answer**

> I wrote the check that compared 1,200 invoices. We saw 24 differences. I traced 18 to a cutoff rule, but we still need to agree which rule is correct. I’d keep the old export available, review the six unexplained cases with Finance and rerun the same comparison before switching.

</details>

### 02 / Product · Will you ship a higher conversion rate?

A sign-up test ran for one week. The old flow had 80 completions from 400 starts. The new flow had 96 from 400. You defined the completion event. A colleague changed the copy. On the last day you discovered the new flow counted retries as new starts.

**Opening question** — What would you tell the team about the apparent lift?

<details>
<summary>Interviewer questions and scoring cues</summary>

1. Explain the difference between four percentage points and 20% relative growth.
2. Which events would you need before recommending a rollout?
3. 如果暂时无法拿到用户级数据，你还会报告什么？

The raw rates are 20% and 24%. The counting rules differ, so a causal claim is premature. A useful answer proposes one definition for both groups, a deduplication rule, and a check that retries really are counted consistently. Do not invent a corrected rate.

</details>

### 03 / Operations · Faster for whom?

After a support routing change, median first reply time fell from 40 to 24 minutes. The 90th percentile rose from 3 to 5 hours. You wrote the weekend handoff checklist. Another team deployed the routing change. No weekend breakdown is available yet.

**Opening question** — What should the operations lead do next?

<details>
<summary>Interviewer questions and scoring cues</summary>

1. What can you say about the slowest requests without seeing the distribution?
2. How would you test whether weekend handoff matters?
3. 如果只能多看一个切分维度，你会选哪一个？为什么？

The median fell by 16 minutes, while the 90th percentile took two hours longer. Those are different parts of the distribution. Compare similar requests by shift or priority. Explain what observation would change your recommendation. Avoid attributing the change to your checklist without evidence.

</details>

## Switch languages without losing the facts

Answer the opening question in English. Take a follow-up in Chinese. Have your partner circle one number, one negative and one person’s responsibility in both versions. “I traced 18 cases” and “I fixed 18 cases” describe different work.

## Who made this

The [InvisiCopilot team](https://invisicopilot.com/en/) wrote these fictional practice cases. The kit works on paper. For another example, see our [resume-based follow-up exercise](https://invisicopilot.com/en/resources/resume-mock-interview/).
