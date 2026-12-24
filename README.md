# Adar-Salsa

AI models that learn from each other.

Adar-Salsa is a mechanism and a communication protocol that let independent AI models teach one another, while each one keeps its own data and its own model. It is Adar's research and development work, created by Abdullah Mohammed under the Adar AI & Cloud Solutions name.

**Patent filed: GB2630732.2**

# The Problem

Independent AI models often hold knowledge that other models could use but cannot receive directly. One model may recognise a pattern that another has rarely seen, while the second is expert in a pattern that the first lacks.

Pooling the data is often impossible, because the data is sensitive. Sharing the models themselves is often impossible too, because they are built differently, or because each organisation must stay in control of what its model learns.

# What Salsa Does

Salsa lets one model describe what it has learned in a structured message called a **hint**. Another model reads the hint, compares it with its own data, decides whether to trust it, and learns from it locally. What it learns stays with it after the connection ends.

- **Data stays where it is.** Raw records are never sent, and neither are model weights, gradients or raw model outputs (logits).
- **Models can be different.** The two models do not need the same design.
- **The receiver decides.** Each model accepts, reduces or rejects what it is offered.
- **Learning can be undone.** If a change does not hold up, the model goes back to its last safe state.
- **Everyone can teach and learn.** Either side can send or receive, in turn or at the same time.

# How It Works

Each participant is called a **node**. A node holds its own local data and its own AI model, called the **task model**. Every node uses compatible versions of the same communication modules, but the task models can differ.

![Two nodes, each with its own data and model, exchanging alignment, settled meanings, hints and feedback under the Salsa protocol](diagrams/architecture.svg)

Each node works through the same steps:

1. **Feature extraction.** It measures the characteristics of each observation that matter for the patterns of interest. Every node uses the agreed module, so things are measured the same way everywhere.
2. **Manifest construction.** It organises those characteristics into a manifest, which is a structured description with set fields.
3. **Soft pattern grouping.** It gives each manifest a score between zero and one for each pattern group.
4. **Local learning.** It learns from its own data, independently.
5. **Settling meanings.** If new values or groups have appeared, the nodes agree on what they mean before using them in a hint.
6. **Hints.** It creates hints for other nodes and interprets the hints it receives.
7. **Adapting and checking.** It adapts its own model, evaluates the result, and keeps the change or rolls it back.

New local data starts the cycle again. Hints can also continue without new data, building on what has been retained.

## Manifests

A manifest describes one observation. Its core fields are fixed by the protocol, and new fields can only be added by a coordinated update. The values inside a field are open, so a node can describe something new without changing the structure.

An empty value means "unknown". It never means "not there".

In medical imaging, for example, a manifest can cover how the image was taken, the anatomy and regions, measurements, devices, descriptions of the pattern such as size, side and border quality, and patient attributes where known.

## Pattern Groups

A pattern group is a family of manifests that share characteristics. Membership is soft: an observation can belong to several groups with different weights, and the highest score is its primary group. If groups tie, the node tests each option on the same local evidence and keeps the one that performs best.

Groups describe patterns, not classes. Class information, when a node has it, travels separately with its own confidence.

# The Hint

A hint is a structured, versioned description of a pattern group, built by the sender from its own knowledge. It is typically readable by people as well as by models.

![The parts of a Salsa hint message: a group tag, the hint content and the protocol details](diagrams/hint-message.svg)

| Part | What it tells the receiver |
| --- | --- |
| Group tag | Which pattern group the hint is about |
| Manifests | Which family of patterns to consider, with contrasting patterns where relevant |
| Region | Where to look. It guides attention without ruling out other evidence |
| Appearance | What to look for, as a simplified contrast signature and never a raw image |
| Expected effect | What the pattern changes, in which direction and by roughly how much |
| Class | What the sender believes the pattern is, with its own confidence |
| Distinguishing characteristics | How the pattern differs from look-alikes, in readable explanations |
| Group confidence | How far to rely on the hint as a whole |
| Confidence history | Which nodes changed that confidence, and when |

Each message also carries its protocol version, a digest that identifies the module versions, a sequence identifier, and where and when it was made.

The group confidence reflects the sender's recall, accuracy and number of records for that specific group. The underlying figures are not disclosed. The confidence history lets the receiver avoid counting the same evidence twice.

Region and appearance apply to images. In other kinds of data, the same roles are filled by other things: fields in a record, sections of a document, or a time window in an incident log. For example, a hint can point to the period after a service restart and describe a sequence of failed readiness checks to look for.

# The Protocol

The protocol is the shared set of rules that the nodes follow when they communicate.

- **Handshake first.** Before any exchange, the nodes check that their communication modules are identical or compatible. If they are not, the exchange is rejected or clarified, never silently misread.
- **Agree on new words.** A node that meets a new value announces it with a written definition. It is not used in hints until the other node has acknowledged it.
- **Announce new groups.** A node that finds a new kind of pattern announces the group with a description, using broad bands for size and purity rather than exact figures.
- **Ask when unsure.** A receiver can ask for clarification before deciding whether to use a hint.
- **Trusted messages.** Messages pass between authenticated nodes, with integrity and replay protection. Stale, altered or out-of-version messages are rejected.
- **Useful feedback.** A receiver can reply, report how well a hint fits its data, and separately say whether it was used and what difference it made. Feedback gives the sender no authority over the receiver.

The messages are `HANDSHAKE`, `VALUE_ANNOUNCE`, `ACK`, `NACK`, `CLARIFY`, `HINT` and `FEEDBACK`, with `GROUP_ANNOUNCE`, `GROUP_ACK`, `GROUP_MERGE` and `GROUP_RETIRE` for managing groups.

## How a Hint Travels

![A hint passing from the sending node to the receiving node, with clarification, a decision and feedback on the way back](diagrams/hint-exchange.svg)

The sender finishes its local update, settles any new meanings, then builds the hint and checks it against the protocol. The receiver verifies it, matches it to its own data and takes its decision. Feedback then goes back to the sender. The same steps run in the other direction, and both can happen in the same period.

Salsa can connect more than two nodes. Hints can go directly between nodes, through a coordinating server that relays or combines them, or both. In every arrangement, each receiver controls its own model.

# Learning Phases

![The setup phases 0 to 2, followed by the repeating phases 3 and 4](diagrams/learning-phases.svg)

| Phase | What happens |
| --- | --- |
| 0 | Each node learns on its own how to build and use hints, using public labelled data on findings different from the later ones |
| 1 | The nodes practise exchanging hints on shared public data and align the meaning of their groups |
| 2 | Each node trains its own task model on its own labelled data |
| 3 | New local data arrives. The node updates its descriptions and groups, learns locally and settles new meanings |
| 4 | The nodes exchange hints in both directions, repeating while it keeps improving results on local evidence |

Phases 0 to 2 are the setup. Phases 3 and 4 repeat.

# How the Receiver Decides

![The receiver's decision path, from matching a hint to keeping or rolling back the change](diagrams/receiver-decision.svg)

1. **Match.** The receiver compares the hint with its own manifests and checks the evidence in the places the hint points to. Each observation gets a graded match.
2. **Prepare.** It turns the matches into soft learning targets. Weak matches count for less than strong ones. Nothing in the model has changed yet.
3. **Compare confidence.** If the receiver already has a label for the group, the hint's confidence competes with the confidence of that label, and a stronger hint can replace the label. If it has no label, the sender's confidence decides.
4. **Accept, reduce or reject.** A rejected hint changes nothing. An accepted hint adapts the receiver's model on its own observations. A reduced one does the same with less weight.
5. **Check.** The receiver saves its last safe state first, then compares before and after. It can require an improvement for the target group without unacceptable loss on the others.
6. **Keep or roll back.** If the result holds, the learning is kept. If not, the model, any changed labels and everything else the hint changed are restored together.

When several senders send hints about the same group, the receiver clusters them by the label they support. Agreement strengthens a cluster, but only independent sources count as agreement.

# After the Connection Ends

![A receiving node using its retained knowledge on a new observation, with no link to the sender](diagrams/after-disconnection.svg)

What the receiver has learned is its own. It handles new observations with its own model, without further hints and without any service from the sender. Its earlier strengths stay available too.

# Privacy

Hints and feedback can still reveal something about the data they summarise, so Salsa can limit what they carry:

- Messages contain permitted fields only, with no pixels or raw records.
- Hint values are rounded into coarse steps.
- A hint needs a minimum group size.
- Differential privacy can be applied to hint statistics.

# An Example

A first hospital has labelled images of a finding. A second hospital has images that contain the same finding, but no labels for it.

The first hospital sends a hint. The second checks that it is compatible, matches it to its own images and, with no label of its own, relies on the sender's confidence. It accepts the hint, saves its current state, and adapts its own model. It then checks the new finding and its effect on other findings. If the result does not hold, it goes back to the saved state. If it does, it keeps the learning and can identify possible cases after disconnecting.

No images and no model parameters pass between the hospitals. For a different finding, the roles can reverse.

# Where It Can Apply

The structure of manifests and hints is set by the protocol, and their content adapts to the field:

- Medical imaging and other kinds of imaging
- Community and incident records
- Documents
- Configuration templates, such as container orchestration templates
- Fashion
- Robotics, autonomous vehicles, drones and other autonomous systems

# The Name

## Adar

Adar is the Mesopotamian name for the month of March. It marks the transition from winter to spring, symbolising renewal, growth and new beginnings. Adar is the company name, and Salsa is its research work.

# Ownership

Adar-Salsa, Adar Salsa, SALSA, SALSA Inter-Model Teaching Mechanism, SALSA Communication Protocol, Adar AI and Adar AI & Cloud Solutions are names used by Abdullah Mohammed.

# Contact

hello@adarcloud.co.uk

# License

Copyright (c) 2026 Abdullah Mohammed. All rights reserved. No use, copying or distribution is permitted without written permission. No patent rights are granted. See [LICENSE.md](LICENSE.md).
