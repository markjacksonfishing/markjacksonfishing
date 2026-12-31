![Mark Jackson](https://i.ibb.co/zPzLYSB/IMG-0669.jpg)

### Security, compliance & AI governance leader

I build security and AI governance programs that make AI systems auditable — where governance evidence is something the system emits, not something a person remembers. Models change, prompts get edited, and new tools get wired in every sprint; governance has to keep pace or it turns into paperwork describing a system that no longer exists.

Underneath that is 20+ years of platform and infrastructure engineering, so I can sit with an auditor in the morning and review an engineer's architecture in the afternoon — and design controls engineers will actually use.

<table>
  <tr>
    <td><strong>Security & Compliance</strong></td>
    <td>
      - SOC 2 Type II program leadership and audit readiness<br>
      - Third-party penetration testing program and remediation<br>
      - Vendor and third-party risk, security policy, customer security & AI diligence
    </td>
  </tr>
  <tr>
    <td><strong>AI Governance</strong></td>
    <td>
      - Programs built on the NIST AI RMF: charter, AI inventory, risk tolerance, design-review gates<br>
      - ISO/IEC 42001<br>
      - Shadow-AI detection and data-governance controls
    </td>
  </tr>
  <tr>
    <td><strong>Agent Security</strong></td>
    <td>
      - Authorization, containment, observability, and tamper-evident records for autonomous AI systems<br>
      - Founder, <a href="https://www.anuclei.com">Anuclei</a> — building Multisynapse, a governance, observability, and evaluation platform for AI agents
    </td>
  </tr>
</table>

## Writing

[What Claude sent to Sift, and what my Mac couldn't tell me](./blog/claude-sift-mac-audit.md) · December 31, 2026

I audited Claude Desktop, Claude Code, Cowork and Chrome, examining account-linked Sift tracking, remote tools, diagnostic telemetry, system permissions, third-party plugins and local data retention. Includes an evidence-based assessment and practical enterprise AI governance tests.

[Same Record, Different Layout: What Five Prompt-Injection Guards Flagged](https://www.anuclei.com/blog/same-record-different-layout) · December 31, 2026

I ran five open prompt-injection classifiers over a small probe set. For three of the five, whether a harmless tool result was flagged depended on how it was laid out. The post gives the counts, what one of the model authors confirmed, and what a small set cannot show.

## Open work

Small, runnable tools and datasets from [Anuclei](https://www.anuclei.com), all open.

- **[decidecheck](https://github.com/anuclei/decidecheck)** tells you how far you can trust a decision model on your own cases, before you let it decide anything without a person looking.
- **[retaincheck](https://github.com/anuclei/retaincheck)** reports what LLM providers keep from your API requests, for how long, and how to stop it.
- **[chaincheck](https://github.com/anuclei/chaincheck)** checks whether a hash-chained audit log is still one chain.
- **[agent-probes](https://huggingface.co/datasets/anuclei/agent-probes)** is a small probe set for pushing on AI agents, with a clean twin beside every planted attack.
- **[guard-audit](https://huggingface.co/spaces/anuclei/guard-audit)** runs five open prompt-injection classifiers over those probes, with the harness and every result. One of the model authors has reviewed and confirmed the scoring.

More on [Hugging Face](https://huggingface.co/anuclei) and [GitHub](https://github.com/anuclei).

<div align="center">
  <h2>Foundation</h2>
  <img src="https://img.shields.io/badge/Security-Compliance-B22222?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="Security & Compliance" />
  <img src="https://img.shields.io/badge/AI%20Governance-Risk-6A0DAD?style=for-the-badge" alt="AI Governance" />
  <img src="https://img.shields.io/badge/Agent%20Security-Controls-8B0000?style=for-the-badge" alt="Agent Security" />
  <img src="https://img.shields.io/badge/LLM%20Evaluation-Probes-6A0DAD?style=for-the-badge" alt="LLM Evaluation" />
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-blue?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Terraform-IaC-623CE4?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge" alt="AWS" />
  <img src="https://img.shields.io/badge/Vercel-Deploys-black?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Go-CLI%20Tools-blue?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-Scripting-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-Web-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-Web-black?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-Automation-green?style=for-the-badge&logo=github-actions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Docker-Containerization-blue?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Ollama-Local%20Models-black?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Machine%20Learning-PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="Machine Learning" />
  <img src="https://img.shields.io/badge/Hugging%20Face-Datasets-FFB000?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" />
</div>

<div align="center">
  <h2>Open Source Governance & Leadership</h2>
  <p>Long before AI governance, I was doing governance in open source.</p>
  <a href="https://www.credly.com/users/marky-jackson" target="_blank">View my Credly profile</a>
  <!-- Badge Images -->
  <div>
    <img src="./speaker-kubecon-cloudnativecon-north-america-2022.png" alt="KubeCon 2022 Speaker" width="150" height="150" />
    <img src="./cdcon-2022-speaker.png" alt="cdCon 2022 Speaker" width="150" height="150" />
    <img src="./cdcon-2020-speaker.png" alt="cdCon 2020 Speaker" width="150" height="150" />
    <img src="./exam-developer-certified-backstage-associate.png" alt="Certified Backstage Associate" width="150" height="150" />
  </div>

  <!-- Table of Achievements -->
  <table>
    <tr>
      <td><strong>Governance</strong></td>
      <td>
        - Jenkins Governance Board – <a href="https://groups.google.com/g/jenkinsci-dev/c/JusGlXCwbx0/m/2yHT3BFcAAAJ">Details</a><br>
        - Kubernetes Release Manager – <a href="https://github.com/markyjackson-taulia/sig-release/blob/master/release-managers.md">Details</a><br>
        - Kubernetes Moderator Co-Lead & Org Member – <a href="https://github.com/kubernetes/community/pull/5783#issuecomment-841935980">Details</a>
      </td>
    </tr>
    <tr>
      <td><strong>Mentorship</strong></td>
      <td>
        - Kubernetes Mentoring Lead – <a href="https://github.com/kubernetes/community/blob/master/mentoring/OWNERS#L6">Details</a><br>
        - Continuous Delivery Foundation Ambassador<br>
        - Google Summer of Code Mentor – <a href="https://summerofcode.withgoogle.com/archive/2019/organizations/4658407594786816">Details</a>
      </td>
    </tr>
    <tr>
      <td><strong>Speaking & Writing</strong></td>
      <td>
        - Speaker: KubeCon + CloudNativeCon NA 2022 – <a href="https://www.credly.com/badges/75f117fb-c312-4baf-811a-9be3d5179203/public_url">Credential</a>, cdCon 2022 – <a href="https://www.credly.com/badges/554b47b8-260b-4f25-8392-6825330e7103/public_url">Credential</a>, cdCon 2020 – <a href="https://www.credly.com/badges/b59dd708-ab91-45b9-bed2-c9d3f132efcf/public_url">Credential</a><br>
        - Featured by CNCF – <a href="https://www.cncf.io/blog/2020/02/18/why-i-contribute-to-the-open-source-community-and-you-should-too/">Read Article</a><br>
        - Talk on AI and ML – <a href="https://www.youtube.com/watch?v=h4hKSXjCqyI">View Talk</a><br>
        - MLOps: An Introduction (CD Foundation) – <a href="https://cd.foundation/blog/2020/05/29/mlops-an-introduction/">Read Blog</a><br>
        - Writing on agent security and AI governance – <a href="https://www.linkedin.com/in/markjacksonfishing">LinkedIn</a>
      </td>
    </tr>
    <tr>
      <td><strong>Certifications</strong></td>
      <td>
        - Exam Developer: Certified Backstage Associate – <a href="https://www.credly.com/badges/1b5a6de3-e6d9-452b-8752-ff8687a94d3a">View Certification</a><br>
        - CCIE #4736<br>
        - <a href="https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/">Certified Kubernetes Administrator (CKA)</a><br>
        - <a href="https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/">Certified Kubernetes Application Developer (CKAD)</a><br>
        - <a href="https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/">Certified Kubernetes Security Specialist (CKS)</a>
      </td>
    </tr>
    <tr>
      <td><strong>Awards</strong></td>
      <td>
        - Most Valuable Jenkins Advocate – <a href="https://www.businesswire.com/news/home/20200924005128/en/DevOps-World-2020-Award-Winners-Announced">Details</a><br>
        - Kubernetes ContribEx Contributor Award – <a href="https://www.kubernetes.dev/community/awards/2022/#contributor-experience">Details</a>
      </td>
    </tr>
  </table>
</div>

#### Background

Previously at Yahoo!, Symantec, HP, AT&T Labs, Sysdig, Equinix Metal (formerly Packet), Hightail (formerly YouSendIt), Blue Cross of California, and Jasmine Multimedia. BA and master's degree from MIT. U.S. Army veteran, with service in Iraq and Afghanistan.

<div align="center">
  <h2>All-Time GitHub Contributions</h2>
  <img src="./contributions.png" alt="Mark Jackson's GitHub Contributions" />
  <p>Total Contributions: <b>22,677</b></p>
</div>

#### Off the Clock

Bass angler (<a href="https://www.bassfinity.com">Bassfinity</a>), home cook — I've contributed recipes to the [cloud-native community cookbook](https://github.com/cncf/cloud-native-community-cookbook) — and SF Giants fan.

![Mark Jackson in nature](IMG_2551.jpeg)
