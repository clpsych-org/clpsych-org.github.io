---
title: CLPsych 2027 Shared Task
---

## CLPsych 2027 Shared Task: Modelling Patient–Therapist Dynamics in Synthetic Therapy Dialogues

### Overview

We propose **CLPsych 2027: Modelling Patient–Therapist Dynamics in Synthetic Therapy Dialogues**, extending previous CLPsych shared tasks on longitudinal mental-health modelling from social-media timelines to multi-turn psychotherapy conversations [1–3]. Earlier tasks focused on identifying psychological states and changes across posts written over time. The proposed task moves to an interactive setting in which a patient’s psychological states unfold in relation to the therapist’s responses and interventions. Patient states may emerge, persist, intensify, diminish, resolve, or shift as the therapeutic conversation develops. At the same time, therapist responses may validate, explore, elaborate, regulate, challenge, or otherwise respond to these evolving states. The objective is therefore not simply to classify individual utterances, but to evaluate whether models can use prior dialogue context to reconstruct how patient states and therapist responses unfold together over time, and to identify interactional patterns associated with subsequent change.

Patient state annotation will be based on the Multimodal Intrapersonal and Interpersonal Dynamics (MIND) framework [4, 11]. MIND represents patient experience through Affect, Behavior, Cognition, and Desire (ABCD), while also characterising therapist responses and the interpersonal dynamics linking the two participants. Securely held psychotherapy sessions will first be abstracted into structured longitudinal representations describing patients’ psychological states, therapist interventions and responses, and their temporal and interactional relations across the session. These representations will guide a state-conditioned synthetic-dialogue generation pipeline, building on research in synthetic dialogue generation for state tracking [5–7] and privacy-conscious synthetic clinical text generation [9, 10]. The original psychotherapy sessions will remain private and will not be released; only validated synthetic dialogues and their corresponding state annotations will form the shared-task dataset. The resulting annotated dialogues will form the basis of three interconnected tasks: dyadic state and response tracking, patient state–therapist response–patient state modelling, and session-level dyadic trajectory summarisation.

### Tasks

**Task 1: Dyadic State and Response Tracking.** Given a synthetic therapist–patient dialogue up to segment *t*, systems will identify the patient’s potentially multi-label ABCD state and the therapist response or intervention directed toward that state. Patient-state annotations will include ABCD category, intensity, adaptiveness, self/other orientation, interpersonal target, and supporting evidence spans. Therapist annotations will capture the response type and target.

**Task 2: Patient State–Therapist Response–Patient State Modelling.** Given an initial patient segment, the therapist’s subsequent response, and the following patient segment, systems will model the state–response–state sequence. Specifically, systems will identify the patient’s initial ABCD state, assess the responsiveness of the therapist’s response to that state, and determine whether and how the patient’s state changes in the subsequent segment (e.g., persists, intensifies, diminishes, resolves, or shifts to a different state). The task therefore evaluates whether models can capture the temporal contingency between patient states, therapist responsiveness, and subsequent patient-state trajectories, without implying a causal effect of the therapist response.

**Task 3: Session-Level Dyadic Trajectory Summarisation.** Given a complete synthetic therapy session, systems will produce a concise, evidence-grounded summary of the patient’s dominant and recurring ABCD states, the therapist’s responsiveness to these states, and how patient states persist or change across successive state–response–state sequences. The summary should identify key interactional patterns and transitions across the session, including recurring adaptive or maladaptive patient states, episodes of particularly high or low therapist responsiveness, and clinically meaningful shifts or continuities in the patient’s subsequent state. Systems should represent the temporal development of the interaction without adding unsupported diagnoses, causal claims, or interpretations not grounded in the dialogue.

### Annotation Framework: The MIND Framework

MIND provides a shared process language for representing intrapersonal and interpersonal dynamics linked to therapeutic change [4]. The benchmark will draw on the following annotation layers:

* **Patient and therapist states:** Affect, Behavior, Cognition, and Desire (ABCD), including presence/intensity, adaptiveness, self/other orientation, and interpersonal target.
* **Therapist responsiveness:** the extent to which the therapist’s response is attuned to the patient’s immediately preceding state and needs.
* **Micro-level outcome:** whether the patient’s state shows positive change, negative change, or relative stability following the interaction.
* **Therapeutic relationship:** local alliance quality and the presence or absence of an alliance rupture.

Together, these annotation layers provide the foundation for all three tasks, representing psychological states, therapist responses, and subsequent patient change within the therapeutic relationship.

### Overall Objective

The three tasks evaluate complementary aspects of longitudinal patient–therapist dynamics. Task 1 focuses on identifying and tracking patient states and therapist responses as they unfold throughout the dialogue. Task 2 examines the temporal relationship between patient states, therapist responsiveness, and subsequent patient-state changes. Task 3 integrates these dynamics into an evidence-grounded, session-level summary of recurring states, therapist responsiveness, and clinically meaningful patterns of change and continuity. The central objective is to develop computational models that can identify, track, model, and summarise psychologically and interactionally meaningful dynamics across evolving psychotherapy dialogues, while establishing a privacy-conscious synthetic benchmark for longitudinal modelling of therapeutic interaction.

### How to Register

Before starting the registration, please ensure that your team has agreed on:

1. the team members, and
2. the team name.

Each team member must also register individually. Team members participating in the task must agree to include the papers listed in the Ethics & Publication section in any publications, whether for this workshop or in future work, that contain information or results derived from the shared task.

* **Individual registration:** [Individual registration form](https://docs.google.com/forms/d/e/1FAIpQLSdLt6DiSdv3xAIGNUHSaEjpgdPGSIpIXhgH6KyFYbLJvpj4Ag/viewform)
* **Team registration:** [Team registration form](https://docs.google.com/forms/d/e/1FAIpQLSezZVdA1Lb7VaBwiHtFY2iiPIJBu64lRoo4qHB63mitE1q_GA/viewform)

### Timeline

* **January 22:** Registration deadline
* **February 5:** Guidelines released (access to the CLPsych 2027 shared task guidelines)
* **February 12:** Training data release
* **To be announced:** Test data release
* **March 21:** All results announced
* **April 4:** Papers due
* **April 15:** Camera-ready papers due

### Organizers

* [Iqra Ali](https://iqraali6887.github.io/iqraalisite/) (Queen Mary University of London)
* [Talia Tseriotou](https://ttseriotou.github.io/) (Queen Mary University of London)
* [Guy Dvir](https://scholar.google.com/citations?user=J_SuN7gAAAAJ&hl=en) (Bar-Ilan University)
* [Guneet Singh Kohli](https://guneetsk99.github.io/) (Queen Mary University of London)
* Wei Xue (Queen Mary University of London)
* [Callum Chan](https://scholar.google.com/citations?user=EM_cKb4AAAAJ&hl=en) (University of Ottawa)
* [Juan Antonio Lossio-Ventura](https://cmn.nimh.nih.gov/people/juan-antonio-lossio-ventura/) (National Institutes of Health)
* [Ayal Klein](https://kleinay.github.io/) (Ariel University)
* [Diana Inkpen](https://www.site.uottawa.ca/~diana/) (University of Ottawa)
* [Dana Atzil-Slonim](https://scholar.google.com/citations?user=GDVgf1YAAAAJ&hl=en) (Bar-Ilan University)
* [Aya Zirikly](https://azirikly.github.io/) (George Washington University & Johns Hopkins University)
* [Maria Liakata](https://www.seresearch.qmul.ac.uk/chcc/people/mliakata/) (Queen Mary University of London & The Alan Turing Institute)

### References

[1] Tsakalidis, A., et al. (2022). Overview of the CLPsych 2022 Shared Task: Capturing Moments of Change in Longitudinal User Posts. *Proceedings of the Eighth Workshop on Computational Linguistics and Clinical Psychology*, 184–198. <https://aclanthology.org/2022.clpsych-1.16/>

[2] Tseriotou, T., et al. (2025). Overview of the CLPsych 2025 Shared Task: Capturing Mental Health Dynamics from Social Media Timelines. *Proceedings of the 10th Workshop on Computational Linguistics and Clinical Psychology*, 193–217. <https://aclanthology.org/2025.clpsych-1.16/>

[3] Ali, I., et al. (2026). Overview of the CLPsych 2026 Shared Task: Capturing and Characterizing Mental Health Changes through Social Media Timeline Dynamics. *Proceedings of the 11th Workshop on Computational Linguistics and Clinical Psychology*, 389–421. <https://aclanthology.org/2026.clpsych-1.32/>

[4] Atzil-Slonim, D. (2025). *Multimodal Intrapersonal and Interpersonal Dynamics (MIND): A Transtheoretical Coding Manual.* <https://osf.io/d5m2x/files/znbfx>

[5] Finch, J. D., & Choi, J. D. (2024). Diverse and Effective Synthetic Data Generation for Adaptable Zero-Shot Dialogue State Tracking. *Findings of EMNLP 2024*, 12527–12544. <https://aclanthology.org/2024.findings-emnlp.731/>

[6] Wang, X., Cheng, X., Song, J., Zhang, T., & Niu, C. (2024). Enhancing Dialogue State Tracking Models through LLM-backed User-Agents Simulation. *Proceedings of ACL 2024*, 8724–8741. <https://aclanthology.org/2024.acl-long.473/>

[7] Xu, H., Li, Z., Tang, W., & Zhang, J. J. (2025). From Schema to State: Zero-Shot Scheme-Only Dialogue State Tracking via Diverse Synthetic Dialogue and Step-by-Step Distillation. *Proceedings of EMNLP 2025*, 1640–1652. <https://aclanthology.org/2025.emnlp-main.85/>

[8] Hoang, V., Rogers, E., & Ross, R. (2026). LLMs as Standardised Patients for Motivational Interviewing: How Faithful Are They? *Proceedings of the 11th Workshop on Computational Linguistics and Clinical Psychology*, 258–270. <https://aclanthology.org/2026.clpsych-1.21/>

[9] Shimizu, S., Baroud, I., Raithel, L., Yada, S., Wakamiya, S., & Aramaki, E. (2025). RecordTwin: Towards Creating Safe Synthetic Clinical Corpora. *Findings of ACL 2025*, 14714–14726. <https://aclanthology.org/2025.findings-acl.759/>

[10] Zhao, Z., & Field, A. (2025). Controlled Generation for Private Synthetic Text. *Proceedings of EMNLP 2025*, 32720–32735. <https://aclanthology.org/2025.emnlp-main.1663/>

[11] Atzil-Slonim, D. (2026). Leveraging theoretical and technological innovations to study the mechanisms that underlie therapeutic change. In L. G. Castonguay, D. Atzil-Slonim, M. Barkham, & W. Lutz (Eds.), *Practice-Based Evidence in the Psychological Therapies: Toward Policy Implications for Research, Training, and Clinical Guidelines* (pp. 157–186). Oxford University Press. <https://doi.org/10.1093/9780197748336.003.0008>

**Contact**  
📧 [**clpsych-2027-shared-task@googlegroups.com**](mailto:clpsych-2027-shared-task@googlegroups.com)

**Information on previous shared tasks is available for [2021](https://clpsych.org/shared-task/2021), [2022](https://clpsych.org/shared-task/2022), [2024](https://clpsych.org/shared-task/2024), [2025](https://clpsych.org/shared-task/2025) and [2026](https://clpsych.org/2026/shared-task), and papers and presentations from previous workshops are available on the ACL anthology ([2022](https://aclanthology.org/volumes/2022.clpsych-1/), [2024](https://aclanthology.org/volumes/2024.clpsych-1/), [2025](https://aclanthology.org/2025.clpsych-1.16.pdf), [2026](https://aclanthology.org/2026.clpsych-1.32.pdf)).**
