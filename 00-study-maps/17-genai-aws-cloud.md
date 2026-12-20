# Generative AI on AWS — Post-Build Study Map

This study map aligns the 8-video *Generative AI On AWS* playlist (`[https://www.youtube.com/watch?v=2WOa4_3Bgtw&list=PLZoTAELRMXVP5zpBfH7pab4aB1LbmCM1z](https://www.youtube.com/watch?v=2WOa4_3Bgtw&list=PLZoTAELRMXVP5zpBfH7pab4aB1LbmCM1z)`) with your build sequence. Treat cloud hosting and AWS-specific services as a **post-build step** once your core application logic, APIs, retrieval/agent workflows, and local Docker builds are working reliably.

---

## 1. Post-Build Playlist Order (Selective Watch)

* **Videos 04 & 05 — End-to-End Gen AI Projects on AWS (#1 & #2):** Watch after your core local/Docker workflow works to see how end-to-end cloud GenAI flows are wired together.


* **Video 06 — End-to-End Advanced RAG App Using AWS Bedrock:** Review selectively for architectural and RAG-on-cloud patterns once your own retrieval pipeline is already working.



---

## 2. Skipped or Deferred Videos

* **Videos 01–03 (Series Intro, Prerequisites & Project Lifecycle):** Skip or skim quickly if your roadmap and core engineering sequence are already clear.


* **Video 07 (AWS Bedrock Crash Course):** Defer unless a specific target role or job description requires AWS Bedrock.


* **Video 08 (Deploying Hugging Face Open-Source on SageMaker):** Defer; heavy SageMaker model-hosting setups are rarely required for entry-level Applied AI / GenAI roles when a clean containerized FastAPI app on lightweight hosting proves end-to-end delivery.



---

## Practical Tips & Best Practices

* **Prove Local & Docker Execution First:** Get your endpoints, schemas, retrieval/agent steps, and evaluation checks running locally and inside Docker before introducing cloud infrastructure.


* **Deploy at Least One Live Project After Core Builds:** Once your core projects are solid, host at least one containerized service publicly so reviewers and interviewers can test a live endpoint.
* **Watch Secrets and Cloud Spend:** Keep API keys out of Git via environment variables/secrets, and stop or clean up cloud instances/resources when not actively testing.

Reference playlist: `[https://www.youtube.com/watch?v=2WOa4_3Bgtw&list=PLZoTAELRMXVP5zpBfH7pab4aB1LbmCM1z](https://www.youtube.com/watch?v=2WOa4_3Bgtw&list=PLZoTAELRMXVP5zpBfH7pab4aB1LbmCM1z)`

Would you like to set up the folder structure and first step for your first project now, or do you have any questions about how this cloud step fits into your build sequence?