# SyncDesk: 5-Minute Video Presentation Script
### *ContextCon Hackathon Submission Walkthrough*
**Total Duration:** Exactly 4:45 – 5:00 minutes

---

### **[0:00 – 0:45] Act 1: The Problem — Context Silos & The Amnesia Paradox**
* **Visual on Screen:** Show the SyncDesk Dashboard with 0 tickets (or a slide explaining context silos).
* **Speaker Script:**
> *"Hi everyone! In modern engineering and customer support, AI agents suffer from a critical problem: **Amnesia**.
> When an engineer or diagnostic agent spends 45 minutes uncovering a gnarly production defect—like an API gateway proxy stripping raw body buffers and breaking Stripe webhook signatures—that knowledge stays trapped inside one ticket or terminal session.
> 
> Two hours later, another customer in Europe reports the exact same root problem with completely different wording. What happens? Another agent starts from scratch, burns 15,000 prompt tokens, and re-invents the wheel.
> 
> For ContextCon, we built **SyncDesk** to prove the core thesis of **Challenge 2: Never Solve It Twice** by using the **Meko Context Engine** as an agentic shared memory layer."*

---

### **[0:45 – 1:45] Act 2: Architecture & How Meko Works**
* **Visual on Screen:** Switch to the Mermaid architecture diagram in `README.md` or point to the Meko Shared Memory Datapack panel on the right side of the dashboard.
* **Speaker Script:**
> *"SyncDesk decouples incident resolution into two synchronized agents powered by Meko:
> 
> First, **InvestigatorAgent-01**. When a novel incident arrives, it runs deep telemetry diagnostics, formulates the root cause, verifies the fix, and commits an **Incident Resolution Pattern** into a governed Meko Datapack (`syncdesk-incident-memory`).
> 
> Second, **ResponderAgent-02**. When any recurring ticket arrives from any channel—Slack, PagerDuty, or customer portal—it queries Meko first. 
> 
> Thanks to Meko's hybrid dense-vector retrieval and cross-encoder reranking, differently phrased customer tickets match the original pattern with high confidence, allowing Agent 2 to apply the verified fix in under one second with over 90% token savings."*

---

### **[1:45 – 3:15] Act 3: Live Interactive Demo**
* **Visual on Screen:** Open the browser at `http://127.0.0.1:8000`. Click **Scenario 1: Stripe Webhook Signature Mismatch**.
* **Speaker Script:**
> *"Let's see this live in action. 
> 
> **Step 1: The Learning Phase.**
> Watch what happens when Customer A submits a novel incident: 'Stripe payment webhooks rejected with 401 signature verification failed'.
> 
> InvestigatorAgent-01 queries Meko—finds no prior match—and initiates deep root-cause analysis. It discovers that the upstream reverse-proxy normalized the body buffer. It tests the patch in a sandbox, and then **commits the pattern to Meko Collective Memory**.
> Look at the token count: 12,480 tokens consumed during deep diagnosis.
> Notice on the right panel: Meko immediately indexes the new Incident Resolution Pattern `IRP-XXXX`.
> 
> **Step 2: Never Solve It Twice.**
> Now, Customer B in another organization submits: 'HMAC signature digest mismatch on incoming payment events through Nginx'. Notice the wording and customer are completely different.
> 
> But look at ResponderAgent-02:
> It queries Meko, achieves an 80.5% semantic match on Agent 1's pattern, skips the entire diagnostic loop, applies the verified fix, and resolves the incident in **45 milliseconds** using only **880 tokens**!
> 
> Look at the comparison banner: **92.9% token reduction**! That is collective memory in action."*

---

### **[3:15 – 4:00] Act 4: Auditability & Custom Ticket Execution (Challenge 7)**
* **Visual on Screen:** Click on the execution timeline step cards to expand thoughts and outputs, then open the **Custom Ticket** modal.
* **Speaker Script:**
> *"SyncDesk also natively solves **Challenge 7: Show Your Work**.
> Every single step, retrieval similarity score, and tool execution is captured in an immutable audit trace. A judge or auditor can expand any card and instantly answer: *'Why did the agent make this decision?'*
> 
> Furthermore, judges can test their own queries using our **Custom Ticket** feature. You can type any variation of database deadlocks or OAuth token errors, and watch Meko's context layer match the correct resolution pattern."*

---

### **[4:00 – 4:45] Act 5: Quantitative Benchmark & Conclusion (Challenge 8)**
* **Visual on Screen:** Switch to the terminal and show the output of `python benchmark.py`.
* **Speaker Script:**
> *"To rigorously prove our efficiency for **Challenge 8: Do More with Fewer Tokens**, we built an automated benchmark suite.
> 
> Across multiple production incident domains:
> - Without Meko (traditional context-stuffing): **44,500 tokens**.
> - With Meko: **2,420 tokens**.
> - **Total token savings: 94.56%** with an average speedup of over **4,000x**.
> 
> In conclusion: SyncDesk proves that AI agents don't have to start from scratch. With Meko as our collective memory layer, engineering and support teams truly **Never Solve It Twice**.
> 
> All code, tests, and documentation are open-source on GitHub. Thank you to HackerEarth, YugabyteDB, and the Meko team!"*
