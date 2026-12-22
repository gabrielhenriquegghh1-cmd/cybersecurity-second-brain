# Cybersecurity Second Brain: from Kevin Mitnick to Zero Trust

**English** | [Português](README.pt-BR.md)

A study notebook built in Gemini Notebook (formerly NotebookLM) for a DIO challenge. It answers questions about social engineering and defensive security using only the sources I selected, and it cites them.

**Open the notebook:** [A Arte da Fuga e da Cibersegurança](https://notebook.google.com/notebook/1d92686b-0163-4f42-b968-ea2fc6418aa6) (Google account required; the content is in Portuguese)

## Objective

Understand how social engineering exploits people, starting from the Kevin Mitnick case, and which current defenses reduce that risk.

My focus is defensive security. Penetration testing and GRC (governance, risk and compliance) appear only as an overview.

## Sources

The notebook has 45 sources. I trust them to different degrees, so they are grouped by the role they play.

| Group | Sources | Why they are here |
| --- | --- | --- |
| **Official references (14)** | NIST: [CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf), CSF 2.0 Resource & Overview Guide, [SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) (Zero Trust), [SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) (authentication), [SP 800-61r3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf) (incident response), [SP 800-115](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf) (security testing), [FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf), FIPS 204 page, two post-quantum project pages and the announcement of the standards. MITRE ATT&CK: [T1566](https://attack.mitre.org/techniques/T1566/), [T1598](https://attack.mitre.org/techniques/T1598/), [T1684.001](https://attack.mitre.org/techniques/T1684/001/) | Published by the organizations that write the standards or maintain the framework. They have the final word when sources disagree. |
| **Mitnick's own account (4 videos)** | How a Hacker Convinced Motorola to Send Him Source Code; Talks at Google; The Art of Invisibility, with FBI agent Jeff Lanza; Sample Speaking Clips | First-hand account of the attacks. Good for what happened, but it is one person's version. |
| **Biographical context (6)** | Wikipedia (Kevin Mitnick); Kevin Mitnick: The Hacker Who Became a Security Legend; four Brazilian YouTube videos | Secondary sources, used for context and never as the basis for a technical control. |
| **Technical explanations (21)** | CSF 2.0: Microsoft Learn, Palo Alto Networks, Arctic Wolf, Kiteworks, Safe Security, SCF, TECBR. ISO 27001: DQS, AmagisTech. Zero Trust, ZTNA and SASE: Tufin, Navijin, Jazz Security, The Network DNA, Zero Trust Architecture Explained. Post-quantum: Encryption Consulting, QCecuring, Check Point, B2Bnetwork, Complete Guide to FIPS 203/204/205, Which NIST PQC Standards Are Final. Web security: OWASP Top 10 | Easier to read than the standards. Several are vendors with products to sell, so I check their claims against the official group. |

### What was removed

The first version had 50 sources. Fourteen were removed: four book PDFs (copyrighted, so they cannot be shared), two AI-generated research reports (they were cited as if they were primary sources) and eight pages that were off topic or were tools and catalogs rather than study material. Nine official NIST and MITRE documents were added.

## Behavior guideline

This instruction is saved in the notebook's chat settings:

> Comporte-se como um especialista em cibersegurança defensiva e engenharia social. Explique em português do Brasil, de forma didática, usando apenas as fontes deste notebook e citando-as. Relacione os casos de Kevin Mitnick com as defesas atuais e avise quando as fontes não cobrirem o assunto.

In English: act as a specialist in defensive security and social engineering; explain in Brazilian Portuguese, in a didactic way, using and citing only this notebook's sources; relate Mitnick's cases to current defenses; say so when the sources do not cover the subject.

![Guideline being saved in the chat settings](evidence/behavior-guideline.jpg)

## Questions and answers

The questions were asked in Portuguese with all 45 sources active. The answers below are summaries in English; the screenshots show the start of each original answer with its citation markers.

### 1. Which social engineering techniques did Mitnick use, why did they work, and how do they map to MITRE ATT&CK?

He impersonated colleagues, IT support and field technicians by phone, and guided victims step by step. It worked because companies trusted anyone who sounded like an insider and had no second channel to confirm identity. The notebook mapped this to Impersonation (T1684.001), Phishing for Information (T1598), its voice variant (T1598.004) and Phishing (T1566).

**Sources cited:** MITRE ATT&CK T1566, T1598 and T1684.001; NIST SP 800-207; NIST SP 800-63B; Sample Speaking Clips; The Art of Invisibility (with Jeff Lanza); O Hacker Lendário; O Hacker Que Humilhou o FBI; O Hacker Que Mais Deu Trabalho para o FBI.

![Answer to question 1](evidence/q1-mitnick-techniques.jpg)

### 2. How did Mitnick get Motorola's source code, and which controls in NIST SP 800-207 and SP 800-63B would have stopped it?

Posing as "Rick" from the Arlington Heights R&D center, he learned that the project manager was on vacation and called her colleague Alicia. He talked her through compressing the code and sending it by FTP to an outside address. When the transfer failed, the security manager lent her his own proxy login. The notebook points to three gaps: trust based on being "internal", access that was not checked per session, and shared credentials.

**Sources cited:** How a Hacker Convinced Motorola to Send Him Source Code; Talks at Google; The Art of Invisibility (with Jeff Lanza); O Hacker Que Mais Deu Trabalho para o FBI; NIST SP 800-207; NIST SP 800-63B; Tufin; Zero Trust Architecture Explained.

![Answer to question 2](evidence/q2-motorola-controls.jpg)

### 3. According to NIST CSWP 29, how do the six CSF 2.0 functions help against that attack?

The answer starts with a warning: the document does not mention Mitnick or Motorola, so the link is an interpretation. Then it applies each function:

| Function | Applied to the case |
| --- | --- |
| Govern | Policy against sharing credentials and releasing code by phone |
| Identify | Source code listed as a critical asset |
| Protect | Training, least privilege, data loss prevention |
| Detect | Alert on an unusual FTP transfer to an unknown address |
| Respond | Cut the session and revoke the exposed account |
| Recover | Find the root cause and update policy and training |

**Sources cited:** NIST CSWP 29 (CSF 2.0); NIST SP 800-61r3; NIST CSF 2.0 Resource & Overview Guide.

![Answer to question 3](evidence/q3-nist-csf-functions.jpg)

Opening a citation shows the exact passage and the document it came from:

![Citation opened on the NIST CSWP 29 passage](evidence/citation-detail.jpg)

### 4. What is the difference between VPN, ZTNA and SASE, and how does it relate to NIST SP 800-207?

A VPN connects the user to a whole network segment, so one stolen login can reach many systems. ZTNA connects a verified user and device to one application at a time. SASE is the cloud platform that combines ZTNA with other security services and SD-WAN. NIST SP 800-207 defines the Zero Trust principles behind them and does not prescribe products.

**Sources cited:** NIST SP 800-207; Navijin; Tufin; The Network DNA; Jazz Security; Zero Trust Architecture Explained.

![Answer to question 4](evidence/q4-vpn-ztna-sase.jpg)

### 5. What changed with the post-quantum standards FIPS 203, 204 and 205, according to the NIST sources?

NIST approved them on August 13, 2024. FIPS 203 (ML-KEM) covers key establishment; FIPS 204 (ML-DSA) is the main digital signature standard; FIPS 205 (SLH-DSA) is a hash-based alternative. They replace methods such as RSA and elliptic curves, at the cost of larger keys and signatures. The answer also makes the point that ties the notebook together: stronger cryptography would not have stopped someone from being talked into sending the file.

**Sources cited:** NIST announcement of the first three standards; FIPS 204 (NIST CSRC); Encryption Consulting; QCecuring; Complete Guide to FIPS 203/204/205; Check Point; B2Bnetwork.

![Answer to question 5](evidence/q5-post-quantum.jpg)

## Checking the answers

A citation shows where an answer came from, not that it is right. Comparing the outputs with the official documents turned up these points:

- **Overstated rule.** Answer 2 says SP 800-63B "prohibits" sharing credentials. The document says users are responsible for not disclosing them, and that its assurance levels are not meant to protect against someone who discloses them on purpose. Phishing-resistant authenticators make sharing harder, but policy and training are still needed.
- **Wrong title.** Answer 3 calls CSWP 29 the "Resource & Overview Guide". That is a different document, [NIST SP 1299](https://csrc.nist.gov/pubs/sp/1299/final). CSWP 29 is the framework itself.
- **Misplaced citations.** In answer 3, some statements about the Motorola case are cited to NIST documents that never mention it. The facts of the case come from the videos cited in answer 2.
- **Missing update.** Answer 5 gives 2030 and 2035 as the dates for retiring RSA and elliptic curves. The final version of [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final), from October 2026, confirms them. It also describes earlier deadlines for the US government's most sensitive systems (end of 2030 for key establishment, end of 2031 for signatures), which the notebook does not mention.
- **Two codes for the same thing.** Answer 1 maps Mitnick's calls to T1598.004 and the study guide to T1566.004. Both are voice phishing: the first is for gathering information, the second for gaining access.
- **Old numbering.** Slide 8 places credential management under "A.9", which is from the 2013 edition of ISO 27001. In the 2022 edition used here, those controls are in A.5 (such as A.5.17, authentication information).
- **Generous wording.** The study guide says Mitnick described his break-ins as "white hat". They were unauthorized and led to a prison sentence.

## Study materials

| File | Content |
| --- | --- |
| [Mind map](materials/mind-map.png) | Social engineering, NIST CSF 2.0, ISO 27001, Zero Trust, authentication and post-quantum cryptography |
| [Slides](materials/slides.pdf) (12) | Introduction for beginners, based on the Motorola case |
| [Study guide](materials/study-guide.pt-BR.md) | Summary, quiz with 10 questions and answer key, essay questions and glossary |

All three were generated by Gemini Notebook, in Portuguese, from the same 45 sources.

## What I learned

- The choice of sources matters more than the prompt. After the official documents were added, the answers started citing NIST and MITRE directly.
- Asking for a specific document in the question gives citations that are easier to check.
- Most of the defenses against Mitnick's attack are about process: confirm identity through another channel, never lend credentials, and limit who can send code outside.

## How this was made

The theme and the original notebook are mine. The answers and study materials were generated by Gemini Notebook. No book, PDF or other third-party source file is stored in this repository.
